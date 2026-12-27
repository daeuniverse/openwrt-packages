#
# OpenWrt packages: honk-geodata, honk-geodata-none
#
# honk depends on honk-geodata, an empty package that brings the geo data as
# v2ray-geoip and v2ray-geosite: the first copy, for a router that cannot
# download one yet. honk then updates the data into its own data directory,
# which takes precedence. "apk add honk-geodata-none" satisfies the dependency
# without the packaged copy: apk removes honk-geodata and, unless something
# else such as dae needs them, the two geo packages.
#
# This file is free software, licensed under the GNU General Public License v3
# or later.

include $(TOPDIR)/rules.mk

PKG_NAME:=honk-geodata
PKG_VERSION:=1
PKG_RELEASE:=1

PKG_LICENSE:=GPL-3.0-or-later

include $(INCLUDE_DIR)/package.mk

define Package/honk-geodata
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Packaged geo data for honk
  PKGARCH:=all
  DEPENDS:=+v2ray-geoip +v2ray-geosite
endef

define Package/honk-geodata/description
 Brings the first copy of the geo data that the geoip and geosite rules of
 honk match against.
endef

define Package/honk-geodata-none
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Leaves out the packaged geo data of honk
  PKGARCH:=all
  # A versioned provide, so that only one of the two can be installed, and a
  # lower version, so that apk never picks this one by itself
  VERSION:=0-r$(PKG_RELEASE)
  PROVIDES:=honk-geodata
endef

define Package/honk-geodata-none/description
 Replaces honk-geodata once honk has its own geo data in its data directory,
 to free the space of the packaged copy.
endef

define Build/Compile
endef

define Package/honk-geodata/install
	true
endef

Package/honk-geodata-none/install = $(Package/honk-geodata/install)

$(eval $(call BuildPackage,honk-geodata))
$(eval $(call BuildPackage,honk-geodata-none))
