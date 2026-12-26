#
# lucky —— LuCI 运行骨架包（不含核心二进制）
#
# 为什么需要它：luci-app-lucky 的 Makefile 里写死了 LUCI_DEPENDS:=+lucky，
# 而官方 gdy666/lucky 的 lucky 包会在编译时下载整个预编译核心
# （lucky_3.5.0_Linux_arm64.tar.gz 13.65 MB，解压后往固件里塞 30 MB 上下），
# 这里只装"启动脚本 + 默认配置 + 两个 helper"，核心由你自己刷机后上传。
#
# 已做的两处防呆（避免没核心时出问题）：
#   1) /etc/init.d/lucky 的 start_service 先判断 /usr/bin/lucky 是否存在，
#      缺失就打一条 logger 后返回 0，不会让 procd 反复拉起不存在的程序刷日志；
#   2) /etc/config/lucky 默认 enabled=0，开机不尝试启动。上传核心后在 LuCI 里打开即可。
#
# 文件位置（构建仓库内）：extpkg/lucky/{Makefile,files/}
# 引用方式（packages.extra.conf）：
#   lucky  https://github.com/tanghuafu-blip/ZWRT-Build-now.git  extpkg/lucky
#   luci-app-lucky  https://github.com/gdy666/luci-app-lucky.git  luci-app-lucky
#
# 注：files/ 下的 lucky.init、lucky-call、lucky-watchdog、luckyuci 取自
#     gdy666/luci-app-lucky（MIT），只对 lucky.init 与 luckyuci 做了上面两处改动。
#     以后想升级 lucky，同步这四个文件即可（保持 LuCI 与核心版本一致）。
#
include $(TOPDIR)/rules.mk

PKG_NAME:=lucky
PKG_VERSION:=3.5.0
PKG_RELEASE:=1

PKG_LICENSE:=MIT
PKG_MAINTAINER:=tanghuafu-blip

include $(INCLUDE_DIR)/package.mk

define Package/lucky
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Lucky runtime skeleton (no core binary)
  PKGARCH:=all
  URL:=https://github.com/gdy666/lucky
endef

define Package/lucky/description
 Runtime skeleton for luci-app-lucky: init script, default UCI config and the
 lucky-call / lucky-watchdog helpers. The Lucky core binary is NOT bundled, so
 the image size is unchanged. Upload your own core to /usr/bin/lucky later.
endef

define Package/lucky/conffiles
/etc/config/lucky
endef

define Build/Prepare
endef

define Build/Compile
endef

define Package/lucky/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) ./files/lucky-call $(1)/usr/libexec/lucky-call
	$(INSTALL_BIN) ./files/lucky-watchdog $(1)/usr/libexec/lucky-watchdog
	$(INSTALL_DIR) $(1)/usr/share/lucky
	echo 'arm64' > $(1)/usr/share/lucky/arch
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/lucky.init $(1)/etc/init.d/lucky
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/luckyuci $(1)/etc/config/lucky
endef

define Package/lucky/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || /usr/libexec/lucky-watchdog sync
endef

define Package/lucky/prerm
#!/bin/sh
if [ -z "$${IPKG_INSTROOT}" ] && [ "$${PKG_UPGRADE}" != 1 ]; then
	/etc/init.d/lucky stop
	/usr/libexec/lucky-watchdog remove
fi
endef

$(eval $(call BuildPackage,lucky))
