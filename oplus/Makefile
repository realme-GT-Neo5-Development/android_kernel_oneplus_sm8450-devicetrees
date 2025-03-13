include $(srctree)/$(src)/dtb-selection.mk

oplus-base-dtbo-OVALTINE := $(if $(filter y,$(CONFIG_ARCH_CAPE)),ovaltine-21841-cape-overlay.dtbo ovaltine-21845-cape-overlay.dtbo)
oplus-base-dtbo-SENNA := $(if $(filter y,$(CONFIG_ARCH_CAPE)),senna-22623-ukee-overlay.dtbo senna-22624-cape-overlay.dtbo senna-22625-cape-overlay.dtbo)
oplus-base-dtbo-UDON := $(if $(filter y,$(CONFIG_ARCH_CAPE)),udon-22803-cape-overlay.dtbo)
oplus-base-dtbo-WLY := $(if $(filter y,$(CONFIG_ARCH_WAIPIO)),wly-20846-waipio-overlay-EVB.dtbo wly-20846-waipio-overlay-preT0.dtbo wly-20846-waipio-overlay.dtbo wly-2084A-waipio-overlay-EVB.dtbo wly-2084A-waipio-overlay-preT0.dtbo wly-2084A-waipio-overlay.dtbo)

ifeq ($(CONFIG_BUILD_ARM64_DT_OVERLAY),y)
oplus-base-targets := \
	ovaltine-21841-cape-overlay.dtbo \
	ovaltine-21845-cape-overlay.dtbo \
	senna-22624-cape-overlay.dtbo \
	senna-22625-cape-overlay.dtbo \
	udon-22803-cape-overlay.dtbo \
	senna-22623-ukee-overlay.dtbo \
	wly-20846-waipio-overlay.dtbo \
	wly-2084A-waipio-overlay.dtbo \
	wly-20846-waipio-overlay-EVB.dtbo \
	wly-2084A-waipio-overlay-EVB.dtbo \
	wly-20846-waipio-overlay-preT0.dtbo \
	wly-2084A-waipio-overlay-preT0.dtbo

ovaltine-21841-cape-overlay.dtbo-base := cape.dtb cape-v2.dtb
ovaltine-21845-cape-overlay.dtbo-base := cape.dtb cape-v2.dtb
senna-22624-cape-overlay.dtbo-base := cape.dtb cape-v2.dtb
senna-22625-cape-overlay.dtbo-base := cape.dtb cape-v2.dtb
udon-22803-cape-overlay.dtbo-base := cape.dtb cape-v2.dtb
senna-22623-ukee-overlay.dtbo-base := ukee.dtb
wly-20846-waipio-overlay.dtbo-base := waipio.dtb waipiop.dtb waipio-v2.dtb waipiop-v2.dtb
wly-2084A-waipio-overlay.dtbo-base := waipio.dtb waipiop.dtb waipio-v2.dtb waipiop-v2.dtb
wly-20846-waipio-overlay-EVB.dtbo-base := waipio.dtb waipiop.dtb waipio-v2.dtb waipiop-v2.dtb
wly-2084A-waipio-overlay-EVB.dtbo-base := waipio.dtb waipiop.dtb waipio-v2.dtb waipiop-v2.dtb
wly-20846-waipio-overlay-preT0.dtbo-base := waipio.dtb waipiop.dtb waipio-v2.dtb waipiop-v2.dtb
wly-2084A-waipio-overlay-preT0.dtbo-base := waipio.dtb waipiop.dtb waipio-v2.dtb waipiop-v2.dtb

dtbo-y := $(strip $(call oplus-dtb-uniq,$(filter $(foreach family,$(oplus-dtb-selected),$(oplus-base-dtbo-$(family))),$(oplus-base-targets))))
endif
dtb-y :=

always-y	:= $(dtb-y) $(dtbo-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
