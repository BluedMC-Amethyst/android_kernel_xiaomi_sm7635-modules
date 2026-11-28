# SPDX-License-Identifier: GPL-2.0

KBUILD_OPTIONS+= DISPLAY_ROOT=$(KERNEL_SRC)/$(M)/../
# LineageOS kernel.mk does not pass the providers' Module.symvers (FP6's
# list plus hw_fence and mmrm, which MiCode's display driver uses). Passed on the command line so
# modpost sees it; it reads Kbuild, not this Makefile.
KBUILD_OPTIONS += KBUILD_EXTRA_SYMBOLS="\
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/mm-drivers/msm_ext_display/Module.symvers \
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/mm-drivers/sync_fence/Module.symvers \
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/securemsm-kernel/Module.symvers \
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/mm-drivers/hw_fence/Module.symvers \
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/mmrm-driver/Module.symvers"

all: modules

modules_install:
	$(MAKE) INSTALL_MOD_STRIP=1 -C $(KERNEL_SRC) M=$(M) modules_install

%:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $@ $(KBUILD_OPTIONS)

clean:
	rm -f *.o *.ko *.mod.c *.mod.o *~ .*.cmd Module.symvers
	rm -rf .tmp_versions

