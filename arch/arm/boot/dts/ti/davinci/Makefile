# SPDX-License-Identifier: GPL-2.0
dtb-$(CONFIG_ARCH_DAVINCI) += \
	da850-lcdk.dtb \
	da850-enbw-cmc.dtb \
	da850-evm.dtb \
	da850-lego-ev3.dtb \
	da850-lego-ev3-adafruit18.dtbo

# Overlays need the symbols.
DTC_FLAGS_da850-lego-ev3 := -@

ifdef CONFIG_LMS2012_COMPAT
dtb-$(CONFIG_ARCH_DAVINCI) += da850-lego-ev3-lms2012.dtb
endif
