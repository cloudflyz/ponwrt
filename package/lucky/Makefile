#
# Lucky - 端口转发 / STUN 内网穿透 / DDNS / 反向代理
# 上游只发预编译二进制（Go），这里直接取 Linux arm64 包安装。
#
include $(TOPDIR)/rules.mk

PKG_NAME:=lucky
PKG_VERSION:=3.5.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)_$(PKG_VERSION)_Linux_arm64.tar.gz
PKG_SOURCE_URL:=https://github.com/gdy666/lucky/releases/download/v$(PKG_VERSION)
PKG_HASH:=e79982e1733d51b3237838e251bbc606e65aad1904884fb65a427d57bb6f83e3

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/lucky
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Lucky - 端口转发 / STUN 穿透 / DDNS / 反向代理
  URL:=https://github.com/gdy666/lucky
endef

define Package/lucky/description
  Lucky 是一个带 Web 面板的网络工具集：端口转发、STUN 内网穿透、
  动态域名（DDNS）、反向代理与 Web 服务。默认面板端口 16601。
endef

# 上游 tarball 根目录直接是 lucky / scripts/，不能走默认的 strip-components
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(TAR) -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/lucky/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/lucky $(1)/usr/bin/lucky
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/lucky.init $(1)/etc/init.d/lucky
	$(INSTALL_DIR) $(1)/etc/lucky
endef

$(eval $(call BuildPackage,lucky))
