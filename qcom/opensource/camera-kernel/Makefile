# Makefile for use with Android's kernel/build system

KBUILD_OPTIONS += CAMERA_KERNEL_ROOT=$(shell pwd)
KBUILD_OPTIONS += KERNEL_ROOT=$(KERNEL_SRC)
# LineageOS kernel.mk passes neither BOARD_PLATFORM nor the providers'
# Module.symvers; amethyst is volcano (same as FP6's camera Makefile).
KBUILD_OPTIONS += BOARD_PLATFORM=volcano
KBUILD_EXTRA_SYMBOLS := \
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/mmrm-driver/Module.symvers \
    $(OUT_DIR)/../sm7635-modules/qcom/opensource/securemsm-kernel/Module.symvers
KBUILD_OPTIONS += MODNAME=camera
# MIUI ADD: Camera_CameraSkyNet
KBUILD_OPTIONS += MODNAME=cameralog
# END Camera_CameraSkyNet

# MIUI ADD: Camera_CameraOpt
KBUILD_OPTIONS += MODNAME=cameramsger
# END Camera_CameraOpt

all: modules

modules dtbs:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS)

modules_install:
	$(MAKE) M=$(M) -C $(KERNEL_SRC) modules_install

clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) clean
