#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=adguardhome-conntrack
PKG_VERSION:=0.107.80
PKG_RELEASE:=4

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/AdguardTeam/AdGuardHome/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=c67cf289f1d4b05c78994f4d1d169962540814a212244eb191cd599795d90278

DNSPROXY_VERSION:=0.83.2
DNSPROXY_SOURCE:=dnsproxy-$(DNSPROXY_VERSION).tar.gz
DNSPROXY_URL:=https://codeload.github.com/AdguardTeam/dnsproxy/tar.gz/v$(DNSPROXY_VERSION)?
DNSPROXY_HASH:=85498aa8214756bdbf3910fdac82fc5dc21b74c7f6dcb5086e6903f81d1d481e

DNSCRYPT_VERSION:=0.0.2
DNSCRYPT_SOURCE:=dnscrypt-$(DNSCRYPT_VERSION).tar.gz
DNSCRYPT_URL:=https://codeload.github.com/AdguardTeam/dnscrypt/tar.gz/v$(DNSCRYPT_VERSION)?
DNSCRYPT_HASH:=9eb3dfc488a2046a7990ae334569be03ec17dcfef5b99d745d0d5a716c68a149

FRONTEND_FILE:=AdGuardHome_frontend-$(PKG_VERSION).tar.gz
FRONTEND_ORIG:=AdGuardHome_frontend.tar.gz
FRONTEND_URL:=https://github.com/AdguardTeam/AdGuardHome/releases/download/v$(PKG_VERSION)
FRONTEND_HASH:=f01f3c7713a8190dd0aaaf18c3f9a0e38235c21d696325bfca9dc681e389d894

# Keep the golden conntrack receiver compatible with netlink v1.8.0.
GO_MOD_PROXY?=https://proxy.golang.org,direct
GO_MOD_SUMDB?=sum.golang.org

PKG_BUILD_DIR:=$(BUILD_DIR)/AdGuardHome-$(PKG_VERSION)

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE.txt
PKG_MAINTAINER:=Dobroslaw Kijowski <dobo90@gmail.com>

ifeq ($(CONFIG_TARGET_ath79_nand_DEVICE_glinet_gl-e750),)
PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16=0
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=github.com/AdguardTeam/AdGuardHome
GO_PKG_BUILD_PKG:=github.com/AdguardTeam/AdGuardHome

AGH_BUILD_TIME:=$(shell date -d @$(SOURCE_DATE_EPOCH) +%FT%TZ%z)
AGH_VERSION_PKG:=github.com/AdguardTeam/AdGuardHome/internal/version
GO_PKG_LDFLAGS_X:=$(AGH_VERSION_PKG).channel=release \
	$(AGH_VERSION_PKG).version=$(PKG_VERSION) \
	$(AGH_VERSION_PKG).buildtime=$(AGH_BUILD_TIME) \
	$(AGH_VERSION_PKG).goarm=$(GO_ARM) \
	$(AGH_VERSION_PKG).gomips=$(GO_MIPS)
endif

include $(INCLUDE_DIR)/package.mk
include ../golang/golang-package.mk
GO_PKG_BUILD_VARS += GOFLAGS=-buildvcs=false

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Network-wide ads and trackers blocking DNS server
	URL:=https://github.com/AdguardTeam/AdGuardHome
	DEPENDS:=$(GO_ARCH_DEPENDS) +ca-bundle
endef

define Package/$(PKG_NAME)/description
Free and open source, powerful network-wide ads and trackers blocking DNS server.
endef

define Download/dnsproxy
	FILE:=$(DNSPROXY_SOURCE)
	URL:=$(DNSPROXY_URL)
	HASH:=$(DNSPROXY_HASH)
endef
$(eval $(call Download,dnsproxy))

define Download/dnscrypt
	FILE:=$(DNSCRYPT_SOURCE)
	URL:=$(DNSCRYPT_URL)
	HASH:=$(DNSCRYPT_HASH)
endef
$(eval $(call Download,dnscrypt))

define Download/frontend
	FILE:=$(FRONTEND_FILE)
	URL_FILE:=$(FRONTEND_ORIG)
	URL:=$(FRONTEND_URL)
	HASH:=$(FRONTEND_HASH)
endef
$(eval $(call Download,frontend))

define Build/Prepare
	$(call Build/Prepare/Default)
	tar -xzf $(DL_DIR)/$(FRONTEND_FILE) -C $(PKG_BUILD_DIR)
	rm -rf $(PKG_BUILD_DIR)/gl-deps/dnsproxy
	mkdir -p $(PKG_BUILD_DIR)/gl-deps/dnsproxy
	$(TAR) -xzf $(DL_DIR)/$(DNSPROXY_SOURCE) -C $(PKG_BUILD_DIR)/gl-deps/dnsproxy --strip-components=1
	cd $(PKG_BUILD_DIR)/gl-deps/dnsproxy && patch -p1 < $(CURDIR)/patches-dnsproxy/0001-upstream-dns-query-mark-sync-with-downstream-connect.patch
	cd $(PKG_BUILD_DIR)/gl-deps/dnsproxy && patch -p1 < $(CURDIR)/patches-dnsproxy/0002-fix-conntrack-lookup-for-redirected-dns.patch
	cd $(PKG_BUILD_DIR)/gl-deps/dnsproxy && \
		GOPROXY=$(GO_MOD_PROXY) GOSUMDB=$(GO_MOD_SUMDB) $(GO_PKG_BUILD_VARS) $(STAGING_DIR_HOSTPKG)/bin/go get github.com/florianl/go-conntrack@v0.4.0 && \
		GOPROXY=$(GO_MOD_PROXY) GOSUMDB=$(GO_MOD_SUMDB) $(GO_PKG_BUILD_VARS) $(STAGING_DIR_HOSTPKG)/bin/go mod tidy
	rm -rf $(PKG_BUILD_DIR)/gl-deps/dnscrypt
	mkdir -p $(PKG_BUILD_DIR)/gl-deps/dnscrypt
	$(TAR) -xzf $(DL_DIR)/$(DNSCRYPT_SOURCE) -C $(PKG_BUILD_DIR)/gl-deps/dnscrypt --strip-components=1
	cd $(PKG_BUILD_DIR)/gl-deps/dnscrypt && patch -p1 < $(CURDIR)/patches-dnscrypt/0001-support-setting-upstream-query-mark-for-vpn-policy.patch
	cd $(PKG_BUILD_DIR) && \
		$(GO_PKG_BUILD_VARS) $(STAGING_DIR_HOSTPKG)/bin/go mod edit -replace=github.com/AdguardTeam/dnsproxy=./gl-deps/dnsproxy && \
		$(GO_PKG_BUILD_VARS) $(STAGING_DIR_HOSTPKG)/bin/go mod edit -replace=github.com/AdguardTeam/dnscrypt=./gl-deps/dnscrypt && \
		GOPROXY=$(GO_MOD_PROXY) GOSUMDB=$(GO_MOD_SUMDB) $(GO_PKG_BUILD_VARS) $(STAGING_DIR_HOSTPKG)/bin/go get github.com/florianl/go-conntrack@v0.4.0 github.com/mdlayher/netlink@v1.8.0 && \
		GOPROXY=$(GO_MOD_PROXY) GOSUMDB=$(GO_MOD_SUMDB) $(GO_PKG_BUILD_VARS) $(STAGING_DIR_HOSTPKG)/bin/go mod tidy
endef

define Build/Compile
	$(call GoPackage/Build/Compile)
endef

define Package/$(PKG_NAME)/install
	$(call GoPackage/Package/Install/Bin,$(1))
endef

define Package/$(PKG_NAME)/conffiles
	/etc/AdGuardHome/config.yaml
endef

$(eval $(call GoBinPackage,$(PKG_NAME)))
$(eval $(call BuildPackage,$(PKG_NAME)))
