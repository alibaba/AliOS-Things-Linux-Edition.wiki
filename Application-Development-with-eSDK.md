使用Extensible SDK(eSDK)开发应用程序，以下步骤基于Ubuntu 16.04 x86_64系统测试通过。

## 开发环境准备
### eSDK安装
eSDK为特定的镜像提供交叉开发工具链、头文件和库、环境配置脚本，以及与yocto环境适配的devtool工具。
以下eSDK运行在x86_64开发环境中，请选择**右键->链接另存为**下载相应的安装脚本：
* [For qemux86-64](http://alios-things-linuxsdk.oss-cn-shanghai.aliyuncs.com/alios-glibc-x86_64-core-image-minimal-core2-64-toolchain-ext-1.2.0.sh)
* [For qemuarm64](http://alios-things-linuxsdk.oss-cn-shanghai.aliyuncs.com/alios-glibc-x86_64-core-image-minimal-aarch64-toolchain-ext-1.2.0.sh)
* [For Raspberrypi 64bit](http://alios-things-linuxsdk.oss-cn-shanghai.aliyuncs.com/alios-glibc-x86_64-rpi-hwup-image-aarch64-toolchain-ext-1.2.0.sh)

运行安装脚本，默认会将eSDK安装在~/alios_sdk：

```sh
$ chmod +x ./alios-glibc-x86_64-core-image-minimal-core2-64-toolchain-ext-1.2.0.sh
$ ./alios-glibc-x86_64-core-image-minimal-core2-64-toolchain-ext-1.2.0.sh
```

### eSDK环境设置
导入环境变量，配置eSDK环境：
```sh
$ cd ~/alios_sdk
$ source environment-setup-core2-64-alios-linux
```
构建用于应用开发的镜像：
```sh
$ devtool build-image [ core-image-minimal | rpi-hwup-image ]
```
构建生成的镜像位于alios_sdk/tmp/deploy/images目录下

启动Qemu，运行构建生成的镜像，以qemux86-64为例：
```sh
$ runqemu qemux86-64 nographic slirp
```

为Eclipse解压用于启动Qemu的Rootfs，如果不使用Eclipse + Qemu，则跳过这一步：
```sh
$ runqemu-extract-sdk tmp/deploy/images/qemux86-64/core-image-minimal-qemux86-
64.tar.bz2 MY_QEMU_ROOTFS
```

## 基于devtool开发应用
### 添加应用
基于eSDK开发应用时，首先需要通过`devtool add`命令添加应用。该命令会根据应用源码，生成指导应用构建过程的`recipe`。用户可以添加本地目录或远程仓库中的源码：

```sh
# 添加本地源码
$ devtool add demo ./demo

Or:
# 添加远程仓库中的源码
$ devtool add demo https://code.aliyun.com/alios-things/linux-demo.git
```
`devtool add`生成的recipe位于`alios_sdk/workspace/recipes`目录下。通过`devtool edit-recipe`命令可以直接访问并修改某个应用的recipe：
```sh
$ devtool edit-recipe demo
```

#### 添加基于Makefile的应用
用户在撰写Makefile时，需要考虑交叉编译的问题（例如使用`CC`变量而非直接使用`gcc`）。撰写基于Makefile的应用时，需要注意几点：

- 应当通过变量引用工具链和相关路径，避免硬编码。常用于Makefile的环境变量包括：

```Makefile
      AS：指定汇编器
      AR：指定打包工具
      CC：指定C编译器
  CFLAGS：指定C编译器的编译选项
     CXX：指定C++编译器
CXXFLAGS：指定C++编译器的编译选项
 DESTDIR：指定安装目录的前缀
      LD：指定静态连接器
 LDFLAGS：指定静态链接器的链接选项
      RM：指定用来移除文件的命令
```
- eSDK会自动地对编译中的标准变量（例如`CC`,`CFLAGS`）进行设置，这些变量会传递给Makefile。
- 在Makefile中使用“=”进行赋值会覆盖eSDK设置的环境变量。如果需要设置默认值，可以通过“?=”进行赋值。如果构建过程中需要向Makefile传递额外的变量，可以通过在recipe中设置[EXTRA_OEMAKE](https://www.yoctoproject.org/docs/2.4/ref-manual/ref-manual.html#var-EXTRA_OEMAKE)或[EXTRA_OECONF](https://www.yoctoproject.org/docs/2.4/ref-manual/ref-manual.html#var-EXTRA_OECONF)变量实现。

例如，上文中的`demo`就是一个基于Makefile的应用。用户可以修改它的recipe，并通过EXTRA_OEMAKE变量指定安装目录，来保证将正确的安装路径传递给Makefile：
```
$ devtool edit-recipe demo
# 添加下面这一行
EXTRA_OEMAKE += "'DESTDIR=${D}'"
```
[这里](https://code.aliyun.com/alios-things/linux-demo-recipe/blob/master/linux-demo_git.bb)提供了一个基本的recipe供大家参考。

#### 添加基于Cmake和Autotools的应用
除了Makefile之外，eSDK还支持Autotools、CMake等较复杂的构建系统。`devtool add`可以为不同的构建系统生成recipe，例如：
```sh
# 添加基于cmake的应用
$ devtool add cmake-demo https://code.aliyun.com/alios-things/linux-demo-cmake.git

# 添加基于autotools的应用
$ devtool add autotools-demo https://code.aliyun.com/alios-things/linux-demo-autotools.git
```
### 构建应用
在添加应用之后，可以通过`devtool build`命令对应用进行构建，或者通过`devtool build-image`直接构建包含应用的完整镜像。
```sh
# 构建应用本身
$ devtool build demo
# 在添加应用之后，构建的镜像直接包含应用
$ devtool build-image [ core-image-minimal | rpi-hwup-image ]
```
如果源码位于本地目录，eSDK会直接在原有目录下进行构建；而对于远程仓库，eSDK会将源码下载到`alios_sdk/workspace/sources`目录下进行构建。eSDK会在构建目录下建立`oe-logs/`文件夹，它包含了构建中每个步骤的日志。

### 下载应用
使用eSDK构建生成的image默认包含sshd，当Qemu或者硬件设备启动并连接到网络后，可以通过`devtool`下载或删除应用。假设目标系统IP地址为`192.168.7.2`：
```sh
# 下载应用
$ devtool deploy-target -s demo root@192.168.7.2
# 删除应用
$ devtool undeploy-target -s demo root@192.168.7.2
```

### 调试应用
可以通过eSDK提供的cross-debugger对应用进行远程调试。
首先，在target上启动gdbserver：
```sh
$ gdbserver 192.168.7.2:2345 demo
```
随后，在host上通过cross-debugger进行远程调试：
```sh
$ source environment-setup-core2-64-alios-linux
$ $GDB
gdb$ target remote 192.168.7.2:2345
gdb$ break main
gdb$ continue
```

## 基于Eclipse开发应用

### Eclipse IDE安装

安装必须的组件
```sh
$ sudo apt install default-jre xterm rpcbind
```

编辑 /etc/init.d/rpcbind文件，添加下面的配置：
```
OPTIONS="-i -w"
```

下载 [Eclipse for AliOS Things](http://alios-things-linuxsdk.oss-cn-shanghai.aliyuncs.com/eclipse-alios-things.tar.gz)并解压到HOME目录：
```sh
$ tar xf eclipse-alios-things.tar.gz
```

### 运行Eclipse
导入eSDK环境变量：

```sh
$ cd ~/alios_sdk
$ source environment-setup-core2-64-alios-linux
```
重启portmap服务：
```sh
$ sudo service portmap restart
```
启动Eclipse IDE
```
$ cd ~/eclipse
$ ./eclipse
```

### Eclipse SDK设置
 - 选择`Window -> Preference`，在左侧列表中选择`Yocto project SDK`；
 - 在`Cross Compiler Options`中选择`Standalone prebuilt toolchain`；
 - 将`Toolchain Root Location` 设置为eSDK安装目录，默认安装目录为~/alios_sdk；
 - 将`Sysroot Location` 设置为`<SDK install dir>/tmp/sysroots/<MACHINE>`；
 - 前两项设置完成后下拉`Target Architecture`设置相应的ARCH；
 - 设置Target Options，选择使用模拟器还是使用真实的硬件。选择使用Qemu模拟器需要指定kernel二进制文件的地址。kernel二进制文件位于`tmp/deploy/images/<MACHINE>`目录，文件名为`bzImage-<MACHINE>.bin`。

### Eclipse IDE创建应用工程
#### 创建Autotool工程
 - 选择`File -> New -> C project`，展开`Yocto Project SDK Autotools project`；
 - 选择`Hello world ANSI C Autotools Project`创建工程，工程创建完毕后在左侧列表框中点击工程名，选择 `Reconfigure project`；
 - 选择`Project -> Build Project`，完成对工程的编译。

#### 创建cmake工程
 - 选择`File -> New -> C project`，展开`Yocto Project SDK CMake Project`；
 - 选择`Hello world C CMake Project Project`创建工程，工程创建完毕后在左侧列表框中可见；
 - 选择`Project -> Build Project`，完成对工程的编译。

### 使用Eclipse IDE进行下载和调试
#### 启动Qemu模拟器
选择`Run -> External Tools -> Externel Tools Configurations`，选择左侧`program`下的配置，对Main选项卡下的Arguments进行配置,将runqemu的第二参数修改为[SDK install dir]/MY_QEMU_ROOTFS/。可以增加一些优化参数比如加上`nographic`，`kvm`。保存后点击run就可以启动Qemu模拟器。
#### 连接配置
在`Run`里面选择Debug Configurations...，然后展开左侧的`C/C++ Remote Application`， 可以看到一个gdb_xxxx_alios_linux的列表项，选择后再在右侧的main选项卡中进行设置，新建一个SSH连接，配置好Target IP地址和用户名密码保存。
#### 配置GDB进行调试
- 切换到Debugger选项卡，选择toolchain中的gdb作为调试工具，位于tmp/sysroots/x86_64/usr/bin/xxxx-alios-linux目录。
- 点击`Search Project`,编译输出的可执行文件
- 设置`Remote Absolute File Path for C/C++ Application`，指定应用程序的下载位置。
- 点击`Debug`就会进去调试界面，支持断点，变量跟踪和单步等常见的调试功能

### 远程运行应用
在`Run`里面选择Run Configurations...，然后展开左侧的`C/C++ Remote Application`， 可以看到一个gdb_xxxx_alios_linux的列表项，选择上一节[连接配置](#连接配置)里面配置好的连接。选择后点击`Run`就可以在target上启动应用，并可以在Eclipse看到应用的打印输出。
#### 添加Eclipse工程到构建系统
通过`devtool`把Eclipse开发的应用添加到image中
```sh
$ devtool add demo ~/eclipse_workspace/demo
$ devtool build demo
$ devtool build-image [image-name]
```
提示：要确保CMake或者Autotool中设置的安装路径是绝对路径。


## IoT应用开发示例
本文提供了一个示例程序，它依赖于eSDK内置的[Linkkit](https://code.aliyun.com/edward.yangx/public-docs/wikis/user-guide/Linkkit_User_Manual)库，能连接阿里云的物联网平台，并进行数据的发送、接收。

### 创建产品和设备
为了让设备连接到阿里云，需要首先在物联网平台上创建产品和设备。首先进入阿里云[IoT首页](https://iot.aliyun.com/)，点击产品中的**物联网平台**并开通(以下图片示例来自2018-09-18之前发布的物联网平台)：

![img](https://img.alicdn.com/tfs/TB1kKa_dwDqK1RjSZSyXXaxEVXa-1920-392.png)

进入物联网控制台后，依次点击页面左侧导航栏的**设备管理**和**产品** 再点击右侧的**创建产品**：

![img](https://img.alicdn.com/tfs/TB1TLDXdrrpK1RjSZTEXXcWAVXa-1920-569.png)

随后，输入产品名称并选择产品类型，并点击确定完成创建：

![img](https://img.alicdn.com/tfs/TB1hSzbdrvpK1RjSZFqXXcXUVXa-1920-785.png)

在创建产品后，点击页面左侧导航栏的**设备**，再点击右侧的**添加设备**：

![img](https://img.alicdn.com/tfs/TB199_cdAPoK1RjSZKbXXX1IXXa-1920-665.png)

随后，输入产品名称和设备名称，并点击确定完成添加：

![img](https://img.alicdn.com/tfs/TB1hl6odxjaK1RjSZFAXXbdLFXa-1920-1080.png)

添加设备后，系统会生成一个**三元组**，它用于设备连接阿里云时的验证过程：

![img](https://img.alicdn.com/tfs/TB1.OvXdpzqK1RjSZFvXXcB7VXa-1920-685.png)

最后，在产品的消息通信中添加一个自定义的topic, 用于向服务端发送数据和从服务端接收数据:

![img](https://img.alicdn.com/tfs/TB1I7y9dCzqK1RjSZFLXXcn2XXa-1920-908.png)

### 开发应用

#### 基于devtool进行开发
首先，通过`devtool add`指令将示例程序添加到eSDK的工作目录中：

```sh
$ devtool add link-demo https://code.aliyun.com/alios-things/linux-demo-linkkit.git
```

该程序依赖于linkkit库，因此首先要对它的recipe进行修改，告诉eSDK这个程序依赖于linkkit：

```sh
$ devtool edit-recipe link-demo
```

在link-demo_git.bb文件中加上：

```
DEPENDS = "linkkit"
```

现在，对/workspace目录中的源码进行修改，将`~/alios_sdk/workspace/sources/link-demo/link-demo.c`文件中默认的**三元组**替换为在物联网平台上获取的**三元组**：

![img](https://img.alicdn.com/tfs/TB1SmvbdrvpK1RjSZFqXXcXUVXa-1920-252.png)

接下来，可以对示例程序进行构建，并将它下载到设备上：

```sh
# 构建示例程序
$ devtool build link-demo
# 下载程序到设备
$ devtool deploy-target -s link-demo root@192.168.7.2
```
在下载完成后，就可以在设备上直接运行、调试link-demo程序，连接云端并进行通讯了：

![img](https://img.alicdn.com/tfs/TB1pAPbdsfpK1RjSZFOXXa6nFXa-2880-1800.png)

[基于devtool开发Linkkit应用演示](https://v.youku.com/v_show/id_XMzgzODkyODMxMg==.html)

#### 基于Eclipse IDE进行开发
首先，创建一个基于CMAKE的SDK项目：

![img](https://img.alicdn.com/tfs/TB1gCLadpzqK1RjSZFzXXXjrpXa-1435-697.png)

将main.c替换为示例程序中的link-demo.c，随后替换CMakeLists.txt，并将CMakeLists.txt中的
`add_executable (link-demo link-demo.c)`修改为`add_executable (link-demo src/link-demo.c)`：

![img](https://img.alicdn.com/tfs/TB1yK6cdAvoK1RjSZFwXXciCFXa-1440-301.png)

随后，将link-demo.c中的三元组替换为在物联网平台上获取的三元组：

![img](https://img.alicdn.com/tfs/TB1kC_ddsfpK1RjSZFOXXa6nFXa-1440-444.png)

右键点击导航栏中的link-demo，并选择Build Project，对应用进行构建。
现在，点击Run选项卡->Run Configurations进行配置。通过设置Connection选项，可以远程执行应用：

![img](https://img.alicdn.com/tfs/TB14ZzadwHqK1RjSZFPXXcwapXa-1920-1080.png)

还可以点击Debugger选项卡->Debug Configurations进行配置，并进行远程调试：

![img](https://img.alicdn.com/tfs/TB1NNe.dCrqK1RjSZK9XXXyypXa-1920-1080.png)

[基于Eclipse IDE开发Linkkit应用演示](https://v.youku.com/v_show/id_XMzgzODkyMDEzNg==.html)

#### 查看云端日志
示例程序在执行时，会连接到阿里云并进行数据的接收和发送。在物联网平台，可以看到相关的日志：

![img](https://img.alicdn.com/tfs/TB1_YC9dCzqK1RjSZPxXXc4tVXa-1920-609.png)
