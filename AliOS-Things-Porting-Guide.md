**Introduction**

The intent of this document is to tell you **_what to follow_** when porting **_AliOS Things Linux Edition_**, but not **_how to_**, if you want to know how, please refer to “[Yocto Project Board Support Package Developer's Guide](https://www.yoctoproject.org/docs/2.4/bsp-guide/bsp-guide.html)”.

**Basic OS**

**_AliOS Things Linux Edition_** based on Yocto Project defines its own **_DISTRO-AliOS_**, so you must use **_AliOS_** as default **_DISTRO_**, the default version of basic packages is,
- **_u-boot-2017.09_**(meta-yp/meta/recipes-bsp/u-boot/u-boot_2017.09.bb, you can use **_u-boot_2017.09.bbappend_** to modify it)
- **_linux-yocto-4.9.49 and linux-yocto-4.9.155_**(meta-yp/meta/recipes-kernel/linux/linux-yocto_4.9.bb, you can use **_linux-yocto_4.9.bbappend_** to modify it)
- **_glibc-2.24_**(meta-core/meta-base/recipes-core/glibc/glibc_2.24.bb)
- **_gcc-6.3_**(meta-yp/meta/recipes-devtools/gcc/libgcc_6.3.bb)

**Directory Structure**

| DIR | DESCR | Remarks |
| :- | :- | :- |
| bitbake | BitBake is used as a build tool, primary by the Yocto project. | link to ./meta-yp/bitbake/ |  
| build | Configuration and output file. |  |  
| meta-application | **_DEMO_** and other applications. |  |
| **_meta-bsp_** | This directory is used to store BSPs. |  |
| meta-core | DISTRO^SECURITY^VIRTUALIZATION code. |  |
| meta-external | Third party libraries. |  |
| meta-linkx | LinkX modules, including LinkKit,LinkAI,LinkVoice,LinkEdge… |  |
| meta-tfs | TFS modules, including ID2,TEE… | TFS: Trusted Framework Service |
| meta-yp | Yocto Project. |  |
| oe-init-build-env | Shell to init compiling environment. | link to ./meta-yp/oe-init-build-env |
| packages | Cached packages used when compiling. |  |
| README.md | Description of AliOS Things Linux Edition. |  |
| scripts | Yocto project scripts. | link to ./meta-yp/scripts/ |