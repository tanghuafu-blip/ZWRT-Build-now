# openvpn-openssl + kmod-ovpn-backports 编译失败：定位与修复（v6）

## 一、结论先说

**你的判断是对的：问题就在 `kmod-ovpn-backports`，和 `openvpn-openssl` 有没有启用完全无关**——单独只选这个 kmod，也一样编不过。

真正的原因（我把 7.3.0.2026100801 那一版的源码翻出来逐行对过了）：

1. `drivers/net/ovpn/main.c` 第 371 行是 `MODULE_VERSION(OVPN_MODULE_VERSION);`
2. 这个宏**只由 ovpn-backports 的顶层 `Makefile` 注入**，那段逻辑是：

   ```make
   ifneq ("$(wildcard $(PWD)/.version)","")
       version_str := $(tree)/$(branch)-$(kernel_version)-$(backports_commit)
       ccflags-y   += -DOVPN_MODULE_VERSION=\"$(version_str)\"
   ```

   （`.version` 里就是 `tree=ovpn-net-next / branch=main / kernel_version=7.3.0-rc2 / backports_commit=ccc47c0`）
3. 而 OpenWrt 编 kmod 用的是 `make -C <内核树> M=<pkg>/drivers/net/ovpn modules`，**顶层 Makefile 根本不参与**，
   于是 `ccflags-y` 里永远不会出现这个宏 → `'OVPN_MODULE_VERSION' undeclared`。

顺带说一句我上一版补丁为什么没救回来：我把 `NOSTDINC_FLAGS += -DOVPN_MODULE_VERSION=...` 加在了
`MAKE_OPTS:=` **之后**，而 `MAKE_OPTS` 是 `:=`（立即展开），那条追加根本没被展开进去，只剩 sed 那一路在干活。
这版已改成不依赖 `MAKE_OPTS` 的注入点。

## 二、这版怎么修（三重，都在 workflow 一个 step 里）

补丁写进 `feeds/packages/kernel/ovpn-dco/Makefile` 的 `Build/Prepare`：

1. **往 `drivers/net/ovpn/Makefile` 追加 `ccflags-y`**
   —— kbuild 编这个目录时必定读这个文件，是最可靠的注入点：
   ```make
   ccflags-y += -DOVPN_MODULE_VERSION=\"7.3.0.2026100801\"
   ```
2. **直接改 `main.c`**：`MODULE_VERSION(OVPN_MODULE_VERSION)` → `MODULE_VERSION("7.3.0.2026100801")`
   —— 就算 1 因为某种原因没生效，这行也保证宏不再被引用。
3. **prepare 阶段强校验**：如果 `main.c` 里还残留 `OVPN_MODULE_VERSION`，立刻 `::error::` 并中断，
   不会再让你白等三小时。

另外新增了一个兜底 step「编译失败时定位 ovpn-dco」：只在编译失败时运行，单独重编这个包并打印
`error:` 行、日志末尾 30 行、以及补丁是否落地，报错直接出现在日志末尾，方便复制给我。

## 三、怎么用

1. 把本包的 `.github/workflows/build-firmware.yml` 覆盖仓库里的同名文件；
2. `plugins.conf` 里新增了 3 行（你的其他配置原样保留）：

   ```
   openvpn-openssl            # OpenVPN 主体（openssl 后端，替代 mbedtls 版）
   kmod-ovpn-backports        # ovpn-dco 内核模块，openvpn 的 DCO 加速依赖
   luci-app-openvpn           # OpenVPN 的 LuCI 界面
   ```

   同时删掉了原来孤立的那行 `#kmod-ovpn-backports`。
3. 提交后先勾 `check_only` 跑一次（2 分钟，确认 `kmod-ovpn-backports= y`、`openvpn-openssl=y` 都在
   「待应用」里且没有被关掉），再正式编。

## 四、编译时应当看到的结果

```
=== 补丁结果 ===
NN:# OVPN_FIX_V2 —— 只在顶层 Makefile 里注入的 OVPN_MODULE_VERSION，这里补上
NN:printf '\nccflags-y += -DOVPN_MODULE_VERSION=\\"%s\\"\n' ...
[i] ovpn-dco 补丁已应用：drivers/net/ovpn/Makefile 追加 ccflags-y，main.c 版本号已硬编码
```

编译 `ovpn.ko` 的命令行里会出现 `-DOVPN_MODULE_VERSION="7.3.0.2026100801"`，
`kernel/ovpn-dco failed to build` 不再出现。

## 五、如果还失败

新增的兜底 step 会把真实报错打到日志末尾，把那段（或整份 log zip）发我，我按报错继续定位。
大概率只会剩下「backports 与 7.3 内核的其它 API 差异」这种，不再是宏的问题。

## 六、说明（关于 DCO 的取舍）

`kmod-ovpn-backports` 提供的 DCO 只是 OpenVPN 的**数据面加速**，不开 DCO 隧道也能正常跑；
但既然你要保留它，这版就是让这个模块本身能编过，而不是绕过。
`openvpn-openssl` 默认会 `select` 这个 kmod（`OPENVPN_openssl_ENABLE_DCO` 默认 y），所以两者必须一起编，缺一不可。
