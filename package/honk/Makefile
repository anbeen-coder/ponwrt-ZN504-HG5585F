#
# OpenWrt package: honk (eBPF transparent proxy engine with embedded honk-core)
#

PKG_DIR:=$(patsubst %/,%,$(dir $(abspath $(lastword $(MAKEFILE_LIST)))))

include $(TOPDIR)/rules.mk

PKG_NAME:=honk
PKG_VERSION:=0.1.0_beta7
PKG_RELEASE:=1
HONK_TAG:=v0.1.0-beta.7

ifeq ($(ARCH),aarch64)
  HONK_ARCH:=aarch64
  PKG_HASH:=27f7ec240766f0147f309dcd46393bb8a20c7661140523a202574d89309e398d
else ifeq ($(ARCH),x86_64)
  HONK_ARCH:=x86_64
  PKG_HASH:=9f3d224a8dce38f7e151c61407ab6eddb3c7a18275f13eb3743302b1a120c66c
endif

PKG_SOURCE:=honk-core-$(HONK_TAG)-$(HONK_ARCH)-unknown-linux-musl-full.tar.gz
PKG_SOURCE_URL:=https://github.com/daeuniverse/honk/releases/download/$(HONK_TAG)/
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

# 禁止 sstrip 裁剪预编译 Rust 二进制，防止破坏内嵌的 eBPF ELF 与 doona 前端资源
RSTRIP:=:
STRIP:=:

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

define Package/honk
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=eBPF transparent proxy engine (honk-core with embedded doona)
  URL:=https://github.com/daeuniverse/honk
  LICENSE:=GPL-3.0-only
  DEPENDS:=@(aarch64||x86_64) +kmod-veth +kmod-sched-core +kmod-sched-bpf \
           +kmod-nft-core +kmod-nft-queue +kmod-nfnetlink-queue \
           +kmod-nf-conntrack +bpftool-minimal +ip-full +v2ray-geoip +v2ray-geosite \
           +curl +ca-bundle
endef

define Package/honk/description
 honk is an eBPF transparent proxy engine with embedded doona dashboard.
 This package ships the official honk-core static binary and OpenWrt integration,
 and also supports online upgrades via 'honk-install'.
endef

define Package/honk/conffiles
/etc/config/honk
/etc/honk/config.dae
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR) --strip-components=1
	test -f $(PKG_BUILD_DIR)/honk-core
endef

define Build/Compile
endef

define Package/honk/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/honk-core $(1)/usr/bin/honk-core
	$(LN) honk-core $(1)/usr/bin/honk
	$(INSTALL_BIN) $(PKG_DIR)/files/honk-install $(1)/usr/bin/honk-install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(PKG_DIR)/files/honk.init $(1)/etc/init.d/honk
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(PKG_DIR)/files/honk.config $(1)/etc/config/honk
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) $(PKG_DIR)/files/honk.uci-defaults $(1)/etc/uci-defaults/90-honk-autostart
	$(INSTALL_DIR) $(1)/etc/honk
	$(INSTALL_CONF) $(PKG_DIR)/files/config.dae $(1)/etc/honk/config.dae
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	printf '%s\n' '/etc/honk/data/' > $(1)/lib/upgrade/keep.d/honk
	$(INSTALL_DIR) $(1)/usr/share/honk
	$(LN) ../v2ray/geoip.dat $(1)/usr/share/honk/geoip.dat
	$(LN) ../v2ray/geosite.dat $(1)/usr/share/honk/geosite.dat
endef

$(eval $(call BuildPackage,honk))
