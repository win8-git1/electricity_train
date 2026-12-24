# Vscode环境配置



| data       | version | brief                              |
| ---------- | ------- | ---------------------------------- |
| 2026.12.5  | 1.0.0   | gcc+cmake+ninja+openocd 全流程配置 |
| 2026.12.25 | 1.1.0   | 适配ATFE_clang作为编译器           |

需要用到的前置知识（简单了解会用即

1. **cmake 语法**：[现代C++: CMake简明教程](https://www.bilibili.com/video/BV1xa4y1R7vT/?share_source=copy_web&vd_source=397709b76e1626d24f853b432f73e411)
2. **.json 文件语法**：简单了解即可，理解键值对的含义，[带你快速了解Json以及Json的用法](https://www.bilibili.com/video/BV1954y1p7s6/?spm_id_from=333.337.search-card.all.click&vd_source=42adae14d1d304a7ad180e4e37b24910)
3. **Windows / Linux 终端基本指令**：
   - [【新手入门】超全Windows终端CMD常用指令大全（附代码实例+避坑指南）](https://blog.csdn.net/2503_92035671/article/details/163671358?ops_request_misc=&request_id=&biz_id=102&utm_term=终端指令&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-5-163671358.142^v102^pc_search_result_base5&spm=1018.2226.3001.4187)
   - [史上最全的Linux常用命令汇总（超全面！超详细！）](https://wlybsy.blog.csdn.net/article/details/105289038?ops_request_misc=&request_id=&biz_id=102&utm_term=终端指令&utm_medium=distribute.pc_search_result.none-task-blog-2~blog~sobaiduweb~default-2-105289038.541^v3^control&spm=1018.2226.3001.4450)
   - [Windows 终端常用命令，必备！](https://blog.csdn.net/u011074149/article/details/120876427?ops_request_misc=elastic_search_misc&request_id=e35c198d706f1b8b39f2f9eef743016a&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~blog~top_order~default-4-120876427-null-null.541^v3^control&utm_term=windows终端指令大全&spm=1018.2226.3001.4450)

## 一、工具链

### 1. 工具链介绍

#### （1）cmake

负责生成整个工程的构建规则，即生成 makefile，它负责告诉编译器怎么执行编译任务。

#### （2）Ninja

它根据 makefile 文件里面的规则调用 gcc/g++ 编译代码。

#### （3）arm_none_eabi_gcc

面向 arm_cortex 内核的交叉编译工具链，可以实现 .c 文件源码编译和调试，实际编译 .c 源码的软件，生成 .elf 文件（可实际执行的二进制文件）。不过它和纯执行的 .hex 文件不一样，还包括调试所需要的很多信息，相对较大。

#### （4）ATfE(Arm Toolchain for Embedded)

**ATfE** 是 Arm 公司推出的、基于 LLVM 的**免费开源裸机（bare-metal）工具链**，专为 Arm Cortex-M/R/A 等嵌入式处理器设计，**编译速度比gcc快**（源文件数量超过100时会有较为明显的体现）

#### （5）openocd

开源的嵌入式调试软件，通过 swd 协议把 .elf 文件烧录到目标芯片中。

### 2. 工具链下载

**（1）cmake**

[Download CMake](https://cmake.org/download/) 下载网址（这种下载的还是自己下吧，打 rm 还是需要有一点自学能力的）。

目前 cmake 最新版本是 4.5，如果是只进行嵌入式开发的话，版本只要不低于 3.22 就行（CUBE_MX 生成工程的最小 cmake 版本）。不过 linux 系统要注意，不要用最新版本，会有兼容性问题。

**（2）openocd**

[Releases · openocd-org/openocd · GitHub](https://github.com/openocd-org/openocd/releases)

**（3）arm_none_eabi_gcc**

[Tooling / gnu-toolchains-for-arm · GitLab](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/tree/releases/15.3.rel2?ref_type=heads)

![arm-none-eabi 工具链下载页](<image_path/屏幕截图 2026-11-11 004256.png>)

**（4）： arm_clang编译器**

![image-20261225002020194](<image_path/image-20261225002020194.png>)

[Releases · arm/arm-toolchain](https://github.com/arm/arm-toolchain/releases)

根据自己的操作系统选择相应的压缩包

**（4）Ninja**

[Releases · ninja-build/ninja · GitHub](https://github.com/ninja-build/ninja/releases)

下完解压到一个文件夹里面，方便统一管理。

### 3. 环境变量

这个环境变量相当于是告诉终端上哪里去找你的软件。我们编译和烧录本质上都是通过终端进行的，你不告诉终端你软件的位置它肯定找不到，找不到对应的软件编译烧录就无法正常进行，就会报错。

设置中搜索“编辑系统的环境变量”：

![编辑系统环境变量](<image_path/屏幕截图 2026-11-11 024416.png>)

新建后把软件解压后的根目录中的 bin 文件夹路径赋值到里面（环境变量越靠前优先级越高，如果把 Mingw64 放到 arm_none_eabi 的前面，可能会出现错误使用编译器的情况，最好是把编译器放前面）。

![联想截图_20261111100743](<image_path/联想截图_20261111100743.png>)

顺利添加后新开一个终端输入以下指令：

![image-20261225002843795](<image_path/image-20261225002843795.png>)

出现版本号代表安装成功，报红显示找不到就是没装好。

## 二、生成工程

跟 MDK_ARM 没区别，把 toolchain 选项从 MDK_ARM 改成 cmake 即可：

![toolchain 选择 cmake](<image_path/屏幕截图 2026-11-11 105216.png>)

文件夹根目录下右键：通过 vscode 打开，或者在终端输入 `code .` 打开项目。

## 三、VSCode 软件配置

### 1. CMake 生成的工程的各部分解析

新生成的空白工程：

![新生成的空白工程](<image_path/联想截图_20261204164111.png>)

#### （1）CMake 部分

**包含 CMakeLists.txt 和 cmake 文件夹。**

##### CMakeLists.txt 文件

中文注释是我自己写的，可供参考理解。

![CMakeLists.txt](<image_path/联想截图_20261204174228.png>)

##### cmake 文件夹和 CMakePresets.json 文件

![cmake 文件夹](<image_path/联想截图_20261204201439.png>)

![CMakePresets.json](<image_path/联想截图_20261204200500.png>)

讲一下这个 .json 文件：

定义了两个列表 **configurePresets** 和 **buildPresets**。

**configurePresets** 中有三个对象：**default**、**Debug** 和 **Release**。

默认配置：

- **构建执行工具**：Ninja
- 预设生成的构建文件夹路径：根目录下生成一个 build 文件夹
- **编译器选择**：arm_none_eabi_gcc或者starm_clang

Debug 和 Release 两个配置对象都**继承**于最上面的 default，然后分别配置 debug 和 release 的构建类型。

**buildPresets** 中的两个构建对象分别引用了上面两个配置对象。

#### （2）代码结构

![代码结构](<image_path/联想截图_20261204212157.png>)

##### core

**cube_mx 生成的用户应用层代码。**

##### Driver

**HAL 提供的库函数。**

##### middleware

**中间件，包括 FREERTOS 和引入的一些第三方依赖库。**

##### .ld 文件

**非 H7 工程可以忽略。**

### 2. 编译相关

#### （1）插件报错解决方法

![image-20261205023916774](<image_path/image-20261205023916774.png>)

可以看到，我们新生成的工程大概率是这种全红的状态，但这并不代表我们的环境配置有问题，在命令行进行编译是可以正常通过的。这里我来解释一下原因和解决方法：

vscode 本身不带任何语言的编译器和解释器，它只能算是一种编辑器。我们下载的 c_cpp 插件是在你的项目中根据某一编译器的编译规则来检查你的代码是否有问题。我们打开一个新项目，c_cpp 插件默认是用 gcc 进行编译，但是我们嵌入式开发所用到的编译器不是普通的在电脑上跑的 gcc，我们用的编译器是 arm_none_eabi_gcc，这就解释了为什么我们在终端里进行构建可以正常编译，但是代码中会“报错”。

点击右下角的 c/c++ 配置，上面会弹出两个选项，选择 JSON，这时你的根目录下会自动出现一个 `c_cpp_properties.json` 文件，打开该文件。我配好的长这样）：

![c_cpp_properties.json](<image_path/截图_c_cpp_properties.png>)

```json
{
    "configurations": [
        {
            "name": "STM32H723",
            "compileCommands": [
                "${workspaceFolder}/build/Debug/compile_commands.json"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "USE_PWR_LDO_SUPPLY",
                "USE_HAL_DRIVER",
                "STM32H723xx"
            ],
            "cStandard": "gnu23",
            "cppStandard": "gnu++20",
            "intelliSenseMode": "gcc-arm",
            "compilerPath": "E:/cmake_Tool_Chain/arm_gcc_tool_chain/bin/arm-none-eabi-c++.exe"
        }
    ],
    "version": 4
}
```

上面这段是我配好的（原始配置里没有 `compileCommands`，编译器路径也默认指向电脑上的 gcc）。具体 .json 语法这里不多说，大概了解一下就行。

首先是指定编译器路径：“compilerPath” 后面的根据你自己电脑的安装路径，直接复制。

**`intelliSenseMode` 改成 `gcc-arm`**

这里重点说一下 “includePath”，这个需要填的是你的头文件的路径。不过当项目代码量比较大的时候，这样填会很麻烦，可以用另外一种方法去取代它：`compileCommands`。该文件不需要我们自己写，我们可以让 cmake 替我们生成该文件。

在你的 CMakeLists.txt 中添加该行代码，即可在 build 文件夹中生成：

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

这里简单来说可以解释为让 c_cpp 插件去读 cmake，让插件和我们实际的编译器的编译规则保持一致（后面这个 ON 也可以写成 TRUE）。

#### （2）编译指令

cmake 预设，这个东西相当于对 cmake 构建和编译的进一步封装。如果不用 preset，我们生成构建规则要敲的指令要比现在多得多。

生成构建规则：

```bash
cmake --preset Debug
```

如果不用preset构建需要运行的指令：

**cmake  -S. -B build/Debug -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake -DCMAKE_BUILD_TYPE=Debug  **

| cmake  -S.                                               | 在CMakeLists.txt文件夹下执行cmake，生成构建规则， -S.指的是source_directories：CmakeLists.txt文件所在的文件夹 |
| -------------------------------------------------------- | ------------------------------------------------------------ |
| **-B build/Debug**                                       | 选择构建的文件夹，                                           |
| **-G Ninja**                                             | 构建执行工具选择Ninja  -G 是generator                        |
| **-DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake** | 选择工具链文件，我们用gcc编译                                |
| **-DCMAKE_BUILD_TYPE=Debug**                             | 构建类型选择Debug                                            |

**CMAKE_TOOLCHAIN_FILE**和**CMAKE_BUILD_TYPE**都是cmake预先定义好的有特殊用途的变量，只需要赋值即可

编译：

```bash
cmake --build --preset Debug  或者 cmake --build build/Debug 
```

这样就编译成功了（图里用的是 Release 预设，Debug 的流程完全一样）：

![编译成功](<image_path/联想截图_20261204213801.png>)

**使用两种预设的时候注意观察编译出来的FLASH大小变化，用freertos的时候有坑**

### 3. Settings.json

这个有没有其实都行不影响烧录和编译，主要是为了提高我们写代码时的体验

![image-20261205114036122](<image_path/image-20261205114036122.png>)

### 4. 烧录和调试

因为preset给了两种构建类型，所以这里建议新建两个.cfg文件，烧录和Debug相互独立

植到别的板子上要改两处：

- **target/stm32h7x.cfg**：芯片型号，这个根据你们用的芯片自己改，C 板就改成 `stm32F4x.cfg`
- **download.cfg 里 `program` 那行的 elf 路径**：要指向 **Release** 的 elf

#### （1）配置文件

`FLASH_Debug.cfg` ：

```tcl
# 烧录器
source [find interface/cmsis-dap.cfg]
transport select swd

# 芯片型号
source [find target/stm32h7x.cfg]

# 通信速度
adapter speed 1000


reset_config none
gdb breakpoint_override hard
```

`FLASH_Download.cfg` 跟上面一模一样，只是在最后多一行：

```tcl
# 可执行文件路径
program {build/Release/H7_Cmake.elf} verify reset exit
```

烧录指令：

```bash
openocd -f FLASH_Download.cfg
```

#### （2）调试

![image-20261205114757490](<image_path/image-20261205114757490.png>)

改成下面的配置，路径根据自己电脑安装的实际路径填即可，两个是emberprob的，一个是cortex_Debug的

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "cwd": "${workspaceRoot}",
            "type": "emberprobe",
            "request": "attach",
            "name": "EmberProbe_attach",
            "serverpath": "E:/CLionToolchains/openocd_new/bin/openocd.exe",
            "executable": "${workspaceFolder}/build/Debug/H7_Cmake.elf",
            "gdbPath": "E:/cmake_Tool_Chain/arm_gcc_tool_chain/bin/arm-none-eabi-gdb.exe",
            "rtos": "FreeRTOS",
            "runToEntryPoint": "main"
        },
        {
            "cwd": "${workspaceRoot}",
            "type": "emberprobe",
            "request": "launch",
            "name": "EmberProbe_launch",
            "serverpath": "E:/CLionToolchains/openocd_new/bin/openocd.exe",
            "executable": "${workspaceFolder}/build/Debug/H7_Cmake.elf",
            "gdbPath": "E:/cmake_Tool_Chain/arm_gcc_tool_chain/bin/arm-none-eabi-gdb.exe",
            "rtos": "FreeRTOS",
            "runToEntryPoint": "main"
        },
        {
            "cwd": "${workspaceRoot}",
            "type": "cortex-debug",
            "request": "launch",
            "name": "Debug with OpenOCD",
            "servertype": "openocd",
            "serverpath": "E:/CLionToolchains/openocd_new/bin/openocd.exe",
            "searchDir": [
                "E:/CLionToolchains/openocd_new/share/openocd/scripts"
            ],
            "configFiles": [
                "${workspaceRoot}/FLASH_Debug.cfg"
            ],
            "executable": "${workspaceFolder}/build/Debug/H7_Cmake.elf",
            "gdbPath": "E:/cmake_Tool_Chain/arm_gcc_tool_chain/bin/arm-none-eabi-gdb.exe",
            "rtos": "FreeRTOS",
            "runToEntryPoint": "main"
        }
    ]
}
```

**（1）executable：可执行文件路径**

填 Debug 目录下的 .elf文件路径，只有Debug下的.elf文件可以看到数据

![image-20261205120322668](<image_path/image-20261205120322668.png>)

这两种构建的优化程度不一样

**（2）request**

- `launch`：重新烧录覆盖当前代码后调试
- `attach`：直接在当前运行的代码上进行调试

**（3）configFile**

**`cortex-debug` 用它指定 OpenOCD 的配置文件（就是前面写的 FLASH_Debug.cfg)**

**`emberprobe` 没有这个字段，它自己按插件里的调试器/芯片配置去配置OpenOCD，只需要告诉它openocd的路径即可**

**（4）gdbPath、searchDir、serverpath**

- `gdbPath`：arm-none-eabi-gdb.exe 的路径
- `serverpath`：openocd.exe 的路径
- `searchDir`：OpenOCD 的 scripts 目录

### 5:适配ATFE_Clang

**（可看可不看，对编译速度没有太多要求时可以忽略）**

#### 需要修改的文件 

#### （1）： starm-clang.cmake文件

该文件是ST公司夹带的私活，适配ST公司发布的STalcng 想下载这个的唯一途径是下载CUBE_CLT 不好用，我们用的是ARM公司专门支持嵌入式开发的clang，所以要改一下，这里以F4为例（H7和F4的starm-clang.cmake不一样），直接用我改好的替换即可：[F4 starm-clang.cmake](<clang_version/F4/starm-clang.cmake>)、[H7 starm-clang.cmake](<clang_version/H7/starm-clang.cmake>)

![image-20261225004626580](<image_path/image-20261225004626580.png>)

#### （2）： 链接脚本

把READONLY删了即可，不删链接会报错，这东西没啥用，旁边的注释也说了，**只有GCC11支持这个，其他版本可以直接删掉**。改好的链接脚本：[F4 链接脚本](<clang_version/F4/STM32F407xx_FLASH.ld>)、[H7 链接脚本](<clang_version/H7/STM32H723xG_flash.ld>)

![image-20261225004817743](<image_path/image-20261225004817743.png>)

切换 `CMakePresets.json` 里的 `toolchainFile` 即可实现两个编译器的切换

![image-20261225005127229](<image_path/image-20261225005127229.png>)

### 6. 需要用到的插件

![image-20261205114216432](<image_path/image-20261205114216432.png>)

![image-20261205114259250](<image_path/image-20261205114259250.png>)

