**Release Date: 2018.06**

**Release Version: 1.1.0**

------

**Abstract**

AliOS Things Linux Edition is an open-source operating system (OS) for Internet of Things (IoT) released by Alibaba Group.

Based on Yocto Project, AliOS Things Linux Edition is tailored for IoT devices and has powerful features that support IoT device development.

This release of AliOS Things Linux Edition is the first public version. Features involved are listed as follows:

**Security**

AliOS Things Linux Edition is designed to provide high security for IoT devices. In this version, following security features are provided.

* **_Secure boot_** provides integrity protection for bootloader and kernel since system bootup. Only bootloader and kernel signed by the trusted key can boot, and it also provides tamper-proofing protection for bootloader and kernel.

* **_IMA_** is a kernel integrity subsystem. Depends on its security policy, IMA can provide integrity protection for filesystem after system bootup, which means programs and files cannot be tampered illegally and only trusted programs can be run.

* **_AppArmor_**, a popular Mandatory Access Control (MAC) in linux kernel, provides fine-grained access control for programs. Security policies can be defined to provide a minimum permission set for critical programs. What attackers can do is limited even if the program is vulnerable, which can effectively defend 0-day attack.

* **_LUKS_**, an encrypted storage solution, can encrypt the full disk or a specific disk volume. It can protect sensitive data from being exposed even if the disk where data resides in is stolen.

* **_TPM_** supplies security guarantee for other security features based on hardware. It provides high security from silicon level.

**Middleware**

Living Link is platform service which provides customers with a smart devices developerment management platform, especially for smart life area. 

The service includes online device definition, device debugging,device encryption, cloud API, APP development SDK kits, operation management and data analytics, coving the whole lifecycle from smart device development, app development, cloud development and operation management.  

The platform provides services on domestic sites and global sites,to improve device performance of connectivity worldwide.

**Virtualization**

KVM-Virtualization and  Containerization Technology are supported.  

* **_KVM_**(Kernel-based Virtual Machine) is a virtualization infrastructure for Linux on hardware containing virtualization extensions, which turns the Linux kernel itself into a hypervisor. A wide variety of guest operating systems can  work with KVM.  To enable KVM support, "kvm" option should be added into DISTRO_FEATRUES. QEMU is provided as a userspace KVM virtual  machine tool, which supports varieties of operating systems acting as guests. KVMTool, a lightweight userspace tool is also provided, while it only supports Linux guest.  

* **_Containerization_** is an operating-system-level virtualization method for deploying and running distributed applications without launching an entire VM for each application. Instead, multiple isolated systems, called containers, run on a single host and access a single  kernel. To enable container support, "container" option should be added into DISTRO_FEATRUES. Docker, based on Moby project, is provided as a container tool. It utilizes the resource isolation features of the Linux kernel  such as cgroups and kernel namespaces, and also a union-capable filesystem, for example, OverlayFS, to allow independent "containers" to  run within a single Linux instance, avoiding the overhead of starting and maintaining virtual machines.  

**Hardware**

AliOS Things Linux Edition supports the following hardware platforms:

* Intel Generic

* Raspberry Pi 3 Model B

* NXP LS1043A-RDB

* Rockchip RK3308

* VIA ARTiGO A820
