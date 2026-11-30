# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=songloft
PKG_VERSION:=2.13.12
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/songloft-org/songloft/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=323b4f0fc2560baf3c5b31377116c84b824e7cdf06e734985005ce4c6acbc3aa

# GitHub 源码压缩包不包含子模块；单独下载上游锁定的 pkg/tag 提交。
SONGLOFT_TAG_VERSION:=efb3ff6022919b6b0e6b3162fbfa9f7402806a6a
SONGLOFT_TAG_SOURCE:=songloft-tag-$(SONGLOFT_TAG_VERSION).tar.gz
SONGLOFT_TAG_URL:=https://codeload.github.com/hanxi/tag/tar.gz/$(SONGLOFT_TAG_VERSION)?
SONGLOFT_TAG_HASH:=d4afb77311f427ab12b034aa12b2b93f2c7e187771ac97dd4d5b0da51178ed30

PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1

# 构建前运行 script/prepare-web.py 选择严格匹配或最新稳定版。
SONGLOFT_WEB_VERSION:=2.13.6
SONGLOFT_WEB_SOURCE:=songloft-web-embedded-v$(SONGLOFT_WEB_VERSION).tar.gz
SONGLOFT_WEB_URL:=https://github.com/songloft-org/songloft-player-flutter/releases/download/v$(SONGLOFT_WEB_VERSION)
SONGLOFT_WEB_URL_FILE:=songloft-web-embedded.tar.gz
SONGLOFT_WEB_HASH:=e094cbb2a493b1d9028f946dd6ddec66b8b35808974e0b74fcdc3ea1ab9fc27e

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(BUILD_VARIANT)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/golang.mk

define Package/songloft/Default
	SECTION:=net
	CATEGORY:=Network
	TITLE:=A lightweight self-hosted music server
	URL:=https://github.com/songloft-org/songloft
	MAINTAINER:=Entware team, https://entware.net
	DEPENDS:=+ca-bundle
endef

define Package/songloft-lite
	$(call Package/songloft/Default)
	TITLE:=A lightweight self-hosted music server (no web UI)
	VARIANT:=lite
	DEFAULT_VARIANT:=1
endef

define Package/songloft-lite/description
  Songloft is a lightweight self-hosted music server written in Go.
  It supports local music management, network songs, radio stations
  and playlist features. This package is the lite version without
  the embedded web UI.
endef

define Package/songloft
	$(call Package/songloft/Default)
	VARIANT:=full
endef

define Package/songloft/description
  Songloft is a lightweight self-hosted music server written in Go.
  It supports local music management, network songs, radio stations
  and playlist features. This package includes the embedded web UI.
endef

GO_PKG:=songloft
GO_TARGET:=.

# Entware SDK 使用 x64 / armv7 等架构标识，需转换为 Go 的 GOARCH 值。
# Linux/ARM 的 Go 默认 GOARM=7，无需额外设置。
GO_ARCH:=$(subst x64,amd64,$(subst x86_64,amd64,$(subst aarch64,arm64,$(subst armv7,arm,$(ARCH)))))
GO_VARS:=CGO_ENABLED=1 GOOS=linux GOARCH=$(GO_ARCH) CC=$(TARGET_CC)

PKG_SOURCE_VERSION_SHORT:=v$(PKG_VERSION)
PKG_BUILD_TIME:=$(shell TZ=Asia/Shanghai date '+%Y-%m-%d_%H:%M:%S')

# Version 注入裸版本号（不带 v 前缀），客户端设置页会自行拼接 v。
ifeq ($(BUILD_VARIANT),lite)
  GO_TAGS:=lite
  GO_LDFLAGS:=-X 'songloft/internal/version.Version=$(PKG_VERSION)' \
	-X 'songloft/internal/version.GitCommit=$(PKG_SOURCE_VERSION_SHORT)' \
	-X 'songloft/internal/version.BuildTime=$(PKG_BUILD_TIME)' \
	-X 'songloft/internal/version.BuildType=lite'
else
  GO_TAGS:=
  GO_LDFLAGS:=-X 'songloft/internal/version.Version=$(PKG_VERSION)' \
	-X 'songloft/internal/version.GitCommit=$(PKG_SOURCE_VERSION_SHORT)' \
	-X 'songloft/internal/version.BuildTime=$(PKG_BUILD_TIME)' \
	-X 'songloft/internal/version.BuildType=full'
endif

define Download/songloft-tag
  FILE:=$(SONGLOFT_TAG_SOURCE)
  URL:=$(SONGLOFT_TAG_URL)
  HASH:=$(SONGLOFT_TAG_HASH)
endef
$(eval $(call Download,songloft-tag))

define Download/songloft-web
  FILE:=$(SONGLOFT_WEB_SOURCE)
  URL:=$(SONGLOFT_WEB_URL)
  URL_FILE:=$(SONGLOFT_WEB_URL_FILE)
  HASH:=$(SONGLOFT_WEB_HASH)
endef
$(eval $(call Download,songloft-web))

define Build/Prepare
	$(call Build/Prepare/Default)
	mkdir -p $(PKG_BUILD_DIR)/pkg/tag
	tar -xzf $(DL_DIR)/$(SONGLOFT_TAG_SOURCE) -C $(PKG_BUILD_DIR)/pkg/tag --strip-components=1
ifeq ($(BUILD_VARIANT),full)
	mkdir -p $(PKG_BUILD_DIR)/clients/player-build/web-embedded
	tar -xzf $(DL_DIR)/$(SONGLOFT_WEB_SOURCE) -C $(PKG_BUILD_DIR)/clients/player-build/web-embedded
	# 清理未使用的 canvaskit 渲染器变体（仅保留 canvaskit 本体）
	rm -f  $(PKG_BUILD_DIR)/clients/player-build/web-embedded/canvaskit/skwasm* \
	       $(PKG_BUILD_DIR)/clients/player-build/web-embedded/canvaskit/wimp* \
	       $(PKG_BUILD_DIR)/clients/player-build/web-embedded/canvaskit/*.symbols
	rm -rf $(PKG_BUILD_DIR)/clients/player-build/web-embedded/canvaskit/chromium
	# 移除 NotoSansSC OTF（8MB eager loading），CanvasKit 已有 woff2 分片按需加载
	rm -f  $(PKG_BUILD_DIR)/clients/player-build/web-embedded/assets/fonts/NotoSansSC-Regular.otf
	# 从 FontManifest.json 移除 NotoSansSC 条目，避免 Flutter 尝试加载已删除的文件
	python3 -c "\
import json; \
p='$(PKG_BUILD_DIR)/clients/player-build/web-embedded/assets/FontManifest.json'; \
d=json.load(open(p)); \
json.dump([e for e in d if e.get('family')!='NotoSansSC'],open(p,'w'))" 2>/dev/null || true
	# 同步清理 Service Worker RESOURCES map，移除已删除文件的条目（避免 404 缓存请求）
	python3 -c "\
import json,os,re; \
d='$(PKG_BUILD_DIR)/clients/player-build/web-embedded'; \
p=d+'/flutter_service_worker.js'; \
c=open(p).read(); \
m=re.search(r'const RESOURCES = (\{.*?\});',c,re.DOTALL); \
r=json.loads(m.group(1)) if m else {}; \
cl={k:v for k,v in r.items() if k=='/' or os.path.exists(d+'/'+k)}; \
open(p,'w').write(c[:m.start(1)]+json.dumps(cl)+c[m.end(1):]) if m and len(cl)!=len(r) else None" 2>/dev/null || true
endif
endef

define Package/songloft-lite/install
	$(INSTALL_DIR) $(1)/opt/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/songloft $(1)/opt/usr/bin/songloft
	$(INSTALL_DIR) $(1)/opt/etc/init.d
	$(INSTALL_BIN) ./files/S80songloft $(1)/opt/etc/init.d/S80songloft
endef

define Package/songloft/install
	$(INSTALL_DIR) $(1)/opt/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/songloft $(1)/opt/usr/bin/songloft
	$(INSTALL_DIR) $(1)/opt/etc/init.d
	$(INSTALL_BIN) ./files/S80songloft $(1)/opt/etc/init.d/S80songloft
endef

$(eval $(call BuildPackage,songloft-lite))
$(eval $(call BuildPackage,songloft))
