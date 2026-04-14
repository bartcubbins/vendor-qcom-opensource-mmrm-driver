ifeq ($(MMRM_ROOT),)
MMRM_ROOT := $(srctree)/techpack/mmrm
endif

ifneq (, $(filter y, $(CONFIG_ARCH_WAIPIO) $(CONFIG_ARCH_KALAMA) $(CONFIG_ARCH_PINEAPPLE) $(CONFIG_ARCH_SUN) $(CONFIG_ARCH_PARROT)))
include $(MMRM_ROOT)/config/waipiommrm.conf
LINUXINCLUDE += -include $(MMRM_ROOT)/config/waipiommrmconf.h
endif

ifneq ($(CONFIG_ARCH_QTI_VM), y)

obj-$(CONFIG_MSM_MMRM) += driver/
# obj-m += test/

LINUXINCLUDE += -I$(MMRM_ROOT)/vm/common/inc/
obj-$(CONFIG_MSM_MMRM_VM) += vm/be/

else

LINUXINCLUDE += -I$(MMRM_ROOT)/vm/common/inc/

obj-$(CONFIG_MSM_MMRM_VM) += vm/fe/
obj-$(CONFIG_MSM_MMRM_VM) += vm/fe/vm_test/

endif
