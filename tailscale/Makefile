#
# Copyright (C) 2021 CZ.NIC, z. s. p. o. (https://www.nic.cz/)
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
# 嵌入式体积优化（-s -w + ts_include_cli），但不用官方完整 extra-small：
# gl-sdk4-tailscale 需要 useroutes/iptables/advertiseroutes 等，完整 extra-small 会业务不通。
# 生成 omit 列表（v1.92.5）；含 logtail（无需改 gl-sdk4 tailscale.init，校时后即可上传）：
#   GOOS= GOARCH= go run ./cmd/featuretags --min --add=osrouter,unixsocketidentity,debug,useroutes,iptables,advertiseroutes,advertiseexitnode,useexitnode,logtail
# patches/003：仅在 ts_omit_netstack 时避免 invertGSOChecksum panic；现已保留 netstack，补丁仍无害。
# 保留 lazywg（勿 ts_omit_lazywg）：大 tailnet 时仅把近期活跃 peer 装入 wireguard-go，显著降 RSS。
# patches/006：Status() MaxPeers=100（exit node 白名单豁免）；CLI status --json 再精简；
#   prefs 对 tailscale up --exit-node=IP 在 peer 被裁剪时仍允许合法 Tailscale IP；勿改 localapi。
# patches/007：CGNAT /32 路由超过 200 条时合并为 100.64.0.0/10（routemanager.cgnatThreshold，默认 10000）。
# 勿 ts_omit_health：裁掉后 GetInPollNetMap() 恒为 false，tailscale status 永远显示 offline。
# 勿 ts_omit_dns / ts_omit_netstack：gl-sdk4 用 --accept-dns=false + dnsmasq
#   server=/ts.net/100.100.100.100；MagicDNS 应答依赖 HasDNS + netstack 拦截 TUN 上的
#   100.100.100.100:53（userspaceEngine 在 Linux 上不会处理 quad-100 DNS）。
# 参考：https://tailscale.com/docs/how-to/set-up-small-tailscale
#

include $(TOPDIR)/rules.mk

PKG_NAME:=tailscale
PKG_VERSION:=1.104.7
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/tailscale/tailscale/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=fa1c922b33d0f6db6b073800d7a62fa84081323d247b21547c63a98ed7ecac14

PKG_MAINTAINER:=Zephyr Lykos <self@mochaa.ws>, \
		Sandro Jäckel <sandro.jaeckel@gmail.com>
PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DIR:=$(BUILD_DIR)/tailscale-$(PKG_VERSION)
PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
# 标准 OpenWrt 仅识别 PKG_USE_MIPS16；仅用 PKG_BUILD_FLAGS 时 CGO 仍会带 -mips16，
# 导致 runtime/cgo/gcc_mipsx.S 在汇编阶段报 invalid operands。
PKG_USE_MIPS16:=0
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=\
	tailscale.com/cmd/tailscaled

# -s -w：与官方 extra-small 一致，去掉符号表与 DWARF（与文档中 go build -ldflags="-s -w" 一致）
GO_PKG_LDFLAGS:=-s -w -X 'tailscale.com/version.longStamp=$(PKG_VERSION)-$(PKG_RELEASE) (OpenWrt)'
GO_PKG_LDFLAGS_X:=tailscale.com/version.shortStamp=$(PKG_VERSION)

# v1.92.5: router profile + logtail；保留 dns+netstack（无 ts_omit_dns / ts_omit_netstack）
GO_TS_ROUTER_OMIT:=ts_omit_ace,ts_omit_acme,ts_omit_appconnectors,ts_omit_aws,ts_omit_bakedroots,ts_omit_bird,ts_omit_cachenetmap,ts_omit_captiveportal,ts_omit_capture,ts_omit_cliconndiag,ts_omit_clientmetrics,ts_omit_clientupdate,ts_omit_cloud,ts_omit_completion,ts_omit_dbus,ts_omit_debugeventbus,ts_omit_debugportmapper,ts_omit_desktop_sessions,ts_omit_doctor,ts_omit_drive,ts_omit_gro,ts_omit_hujsonconf,ts_omit_identityfederation,ts_omit_kube,ts_omit_linkspeed,ts_omit_linuxdnsfight,ts_omit_listenrawdisco,ts_omit_netlog,ts_omit_networkmanager,ts_omit_oauthkey,ts_omit_outboundproxy,ts_omit_portlist,ts_omit_portmapper,ts_omit_posture,ts_omit_relayserver,ts_omit_resolved,ts_omit_sdnotify,ts_omit_serve,ts_omit_ssh,ts_omit_synology,ts_omit_syspolicy,ts_omit_systray,ts_omit_taildrop,ts_omit_tailnetlock,ts_omit_tap,ts_omit_tpm,ts_omit_useproxy,ts_omit_usermetrics,ts_omit_wakeonlan,ts_omit_webclient

GO_PKG_TAGS:=ts_include_cli,$(GO_TS_ROUTER_OMIT)

include $(INCLUDE_DIR)/package.mk
include ../../gl_feed_common/golang/golang-package.mk

# v1.104.7 的 go.mod 要求 Go >= 1.27.4；当前宿主 golang 为 1.25.7，允许自动拉取匹配工具链
GO_PKG_BUILD_VARS:=$(filter-out GOTOOLCHAIN=%,$(GO_PKG_BUILD_VARS)) GOTOOLCHAIN=auto

define Package/tailscale
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=VPN
  TITLE:=Zero config VPN (embedded router build)
  URL:=https://tailscale.com
  DEPENDS:=$(GO_ARCH_DEPENDS) +ca-bundle +kmod-tun
  PROVIDES:=tailscaled
endef

define Package/tailscale/description
  It creates a secure network between your servers, computers,
  and cloud instances. Even when separated by firewalls or subnets.
  Router-oriented build: keeps routes/firewall/subnet-router features required by
  gl-sdk4-tailscale; smaller than stock tailscaled but not full extra-small.
endef

define Package/tailscale/conffiles
/etc/config/tailscale
/etc/tailscale/
endef

define Package/tailscale/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/etc/init.d $(1)/etc/config
	$(INSTALL_BIN) $(GO_PKG_BUILD_BIN_DIR)/tailscaled $(1)/usr/sbin
	$(LN) tailscaled $(1)/usr/sbin/tailscale
endef

$(eval $(call BuildPackage,tailscale))
