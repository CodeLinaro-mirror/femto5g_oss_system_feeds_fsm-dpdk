PKG_NAME:=libdpdk
include $(TOPDIR)/rules.mk

PKG_VERSION:=23.11.2
DPDK_BUILD_DIR:=$(TOPDIR)/qca/src/dpdk-23.11

PKG_INSTALL:=1
PKG_BUILD_DEPENDS:=meson/host

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/meson.mk

MESON_ARGS+= -Denable_apps=test-pmd -Denable_docs=false -Dcpu_instruction_set=generic -Ddisable_libs=flow_classify -Denable_drivers=common/dpaax,crypto/ipq_eip,net/virtio,net/pcap,net/af_xdp,net/ipsecfp_xdp,mempool/ring,mempool/stack,pcapng -Dmax_ethports=32 -Dmax_lcores=4 -Ddisable_drivers=event/* --buildtype debug

define Package/$(PKG_NAME)
  SECTION:=libs
  CATEGORY:=Libraries
  DEPENDS:=+libbsd +libpcap +libopenssl +zlib +jansson +libatomic +libelf +python3-pyelftools +libxdp +libbpf
  TITLE:=Set of libraries and drivers for fast packet processing
  TARGET_LDFLAGS+=-lpcap
  TARGET_CFLAGS+=-g
endef

define Package/$(PKG_NAME)/description
This is the modified dpdk specific for qualcomm and nss.
endef

define Build/Prepare
	$(CP) $(DPDK_BUILD_DIR)/dpdk-src/*  $(PKG_BUILD_DIR)
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/lib/{librte_*.a,librte_*.so*} $(1)/usr/lib/
endef

define Package/dpdk-tools
  SECTION:=libs
  CATEGORY:=Libraries
  DEPENDS:=+libdpdk +python3
  TITLE:=Set of tools for fast packet processing based on DPDK
endef

define Package/dpdk-tools/description
This is the modified dpdk tools specific for qualcomm and nss.
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/rte_*.h $(1)/usr/include/
	$(CP) $(PKG_INSTALL_DIR)/usr/include/*.h $(1)/usr/include/

	$(INSTALL_DIR) $(1)/usr/include/generic/
	$(CP) $(PKG_INSTALL_DIR)/usr/include/generic/rte_*.h $(1)/usr/include/generic/
	$(CP) $(PKG_INSTALL_DIR)/usr/include/generic/*.h $(1)/usr/include/generic/

	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/{librte_*.a,librte_*.so*,dpdk} $(1)/usr/lib/

	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libdpdk*.pc $(1)/usr/lib/pkgconfig/
endef

define Package/dpdk-tools/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/dpdk-testpmd $(1)/usr/bin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/*.py $(1)/usr/bin/
endef

$(eval $(call BuildPackage,libdpdk))
$(eval $(call BuildPackage,dpdk-tools))
