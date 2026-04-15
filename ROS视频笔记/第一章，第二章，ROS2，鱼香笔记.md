---
标题: 第一章，第二章，ROS2，鱼香笔记
创建时间: 2025-12-11
修改时间: 2026-04-08
---

小车开发，工业控制，
机器开发的困难，


|     |                                                                                                                                         |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- |
|     |                                                                                                                                         |
|     | [课程b战地址](https://www.bilibili.com/video/BV1GW42197Ck/?spm_id_from=333.788.comment.all.click&vd_source=ea35c10f59aa46851935d37df4345603) |
|     |                                                                                                                                         |
|     |                                                                                                                                         |

![Pasted image 20251211193136](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251211193136.png)
![Pasted image 20251211192713](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251211192713.png)
更多的是基于ros2进行机器人的建模仿真，进行建图及导航的实践。以及从零搭建一个真实的机器人系统的教程


## 前言
![Pasted image 20251211192852](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251211192852.png)路径规划以及避障路径规划以及避障

![Pasted image 20251211193024](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251211193024.png)
ros机器人操作系统，机器人操作系统


ros在商业化产品上的缺陷比如，缺乏安全性和实质性的支持，因此，就创建了ros2这个项目

![Pasted image 20251213221903](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251213221903.png)![Pasted image 20251213222126](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251213222126.png)


ROS本质上其实就是用于快速搭建机器人的软件库(核心是通信和工具集）
追求的是:稳定、安全和实时的通信能力!
其他通信的组件还有TCP，MQTT

![Pasted image 20251214140928](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251214140928.png)



操作系统层提供驱动
DDS实现层，==第三方通信组件==，数据分发服务，数据分发服务有很多厂家，
DDS接口层，支持不同厂家的DDS，统一DDS的不同协议的通信的完成
ROS2客户端层
厂家提供了一个中间件，提供了一个叫做接口层主要去实现一个对应的接口层那接口层，能对上提供一个统一DDS的接口然后通过ros2的客户端库，比如说C++APIR版本的Python版本的还有其他语言版本的，就可以去调用这个中间的统一的接口完成通信

![Pasted image 20251214143051](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251214143051.png)



第一个版本是这个FY版本这个版本呢就是小鱼在2021年的时候出的教程和视频配套的第一个版本是这个FY版本这个版本呢就是小鱼在2021年的时候出的教程和视频配套的。
第二个版本HH本书是基于这个版本进行讲解。

可视化调试工具，可视化机器人模型位置坐标关系

建模和运动学工具，建模可以用urdf语言
![Pasted image 20251214145745](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251214145745.png)


![Pasted image 20251214223545|866](https://cdn.jsdelivr.net/gh/monstersjack/obsidian_image@main/image/Pasted%20image%2020251214223545.png)
amd64是指这个系统架构
live-server是最小版应用在具体的软件上

![[Pasted image 20260110152007.png]]

### 四大通信机制
ROS（Robot Operating System）的设计核心是**分布式计算**。为了让不同的节点（Nodes）能够高效协作，它提供了四种核心通信机制。

你可以把这些机制类比为一个公司的协作模式，每种模式对应不同的业务场景：

---

#### 1. 话题 (Topic) —— “广播模式”

这是 ROS 中最常用的通信方式。它基于**发布/订阅 (Publish/Subscribe)** 模型。

* **工作原理**：一个节点发送数据==（发布者）==，其他感兴趣的节点==接收数据（订阅者）==。它们之间不需要知道对方是谁，只要“频率”对上了（话题名一致）就能收到。

* **异步性**：发布者发完就走，不管有没有人听，也不管听的人处理完没有。
* **多对多**：一个话题可以有多个发布者，也可以有多个订阅者。
* **适用场景**：连续、高频的数据流。例如：激光雷达的扫描数据、摄像头的图像、机器人的实时位姿。

#### 2. 服务 (Service) —— “问答模式”

服务基于**请求/响应 (Request/Response)** 模型。

* **工作原理**：一个节点（客户端）发送一个请求，另一个节点（服务端）接收并处理后，返回一个结果。
* **同步性**：客户端发起请求后，通常会**阻塞**（停下来等待），直到收到服务端的回复。
* **一对一**：虽然一个服务端可以给多个客户端提供服务，但每一次具体的交互都是点对点的。
* **适用场景**：逻辑判断或离散的任务。例如：请求开关某个传感器、计算机视觉识别物体的坐标、计算路径点。

#### 3. 参数 (Parameter) —— “共享字典”

参数本质上是一个**全局共享变量池**。

* **工作原理**：节点可以将配置信息存入==参数服务器==（ROS 1）或节点参数接口（ROS 2），其他节点可以随时查询或修改。
* **静态/低频**：不适合传递动态数据，通常用于初始化配置。
* **全局可见**：在同一个 ROS 网络中，大家都能访问。
* **适用场景**：机器人的物理参数（如轮距、质量）、控制算法的 PID 参数、传感器启动的端口号。

#### 4. 动作 (Action) —— “任务管理模式”

动作是针对**长耗时任务**设计的，它是服务（Service）的增强版，增加了中间过程的反馈。

* **工作原理**：客户端发送一个“目标”（Goal），服务端执行任务。在执行过程中，服务端会不断发回“反馈”（Feedback），任务结束后发送“结果”（Result）。
* **可中断**：客户端可以在中途取消任务。
* **非阻塞**：客户端发送目标后可以继续干别的事，通过回调函数获取进度。
* **适用场景**：需要时间执行的复杂动作。例如：导航（从 A 点走到 B 点）、机械臂抓取物体。

---

#### 四大通信机制对比表

| 机制              | 模式   | 实时性 | 反馈    | 关系  | 典型应用       |
| --------------- | ---- | --- | ----- | --- | ---------- |
| **Topic**话题     | 异步广播 | 高   | 无     | 多对多 | 传感器数据、里程计  |
| 服务**Service**   | 同步问答 | 中   | 有（结果） | 一对一 | 模式切换、简单计算  |
| 参数**Parameter** | 静态共享 | 低   | 无     | 全局  | 硬件参数、PID配置 |
| 动作**Action**    | 异步反馈 | 中/低 | 有（进度） | 一对一 | 自动导航、路径规划  |
## 第二章

### 2.1
编写第一个节点
![[Pasted image 20260114180016.png]]

g++导入库非常麻烦，例如这种库rclcpp，所以最好还是用cmake编译运行节点，添加依赖什么的都比较方便


```info
[WARN] [1768384691.249813658] [python_node]: 你好 Python 节点！
```
【日志级别】 【时间戳】 【节点名字】



| 特性       | 头文件 (Header Files)   | 库文件 (Library Files)                   |
| :------- | :------------------- | :------------------------------------ |
| **文件后缀** | `.h`, `.hpp`, `.hxx` | `.lib`, `.a` (静态); `.dll`, `.so` (动态) |
| **内容**   | 函数声明、类/结构体定义、宏       | 编译后的函数二进制实现代码                         |
| **生命周期** | 仅在编译期需要              | 链接期(静态库) 或 运行期(动态库)需要                 |
| **可读性**  | 源码形式，人类可读            | 二进制形式，不可直接阅读                          |
| **主要功能** | 提供接口信息，确保类型安全        | 提供具体功能实现，减小重复编译                       |
| **分发方式** | 随源码或 SDK 开发包提供       | 随 SDK 提供或作为运行环境存在                     |
|          | 说明书                  | 实体店                                   |

 
![[CMakeLists.txt]]
![[Pasted image 20260120193206.png]]


### 2.2
printenv |grep PYTHON 是查看系统中所有和 Python 相关的环境变量

下面这些都是针对python的
```bash
jack@jack-ubuntu:~/a_document/ROS笔记和文件/ros2bookcode-master笔记/chapt2/test2/install/demo_python_pkg/lib/pyt
hon3.10/site-packages/demo_python_pkg$ printenv |grep PYTHON

ROS_PYTHON_VERSION=3
PYTHONSTARTUP=/home/jack/.config/Code/User/workspaceStorage/32fc9dff20c12af0c3977b8e71fa8db8/ms-python.python/pythonrc.py
VSCODE_PYTHON_AUTOACTIVATE_GUARD=1
PYTHONPATH=/opt/ros/humble/lib/python3.10/site-packages:/opt/ros/humble/local/lib/python3.10/dist-packages
PYTHON_BASIC_REPL=1
```
PYTHONPATH=/opt/ros/humble/lib/python3.10/site-packages:/opt/ros/humble/local/lib/python3.10/dist-packages这是环境变量中可运行的模块包，
可被导入的模块包（比如 rclpy 是模块，不是可直接运行的程序）；代码中 import 的模块，相当于一些函数和工具，必须在 PYTHONPATH 列出的目录中，Python 才能找到；
 
### 使用==功能包==构建指令集合

功能包是pkg，package


#### 功能包的定义
```ros
demo_python_pkg2/                  # 功能包根目录
├── demo_python_pkg2/              # Python 模块主目录，放置节点代码的位置，运行代码，
│   ├── __init__.py                # Python 包标识，标识文件
│   ├── talker.py                  # 示例：发布者节点代码
│   └── listener.py                # 示例：订阅者节点代码
├── resource/                      # 资源目录
│   └── demo_python_pkg2           # ament 资源标记文件
├── test/                          # 测试目录，单元测试文件，并形成报告，我们的学习中没有什么用
│   ├── test_copyright.py
│   ├── test_flake8.py
│   └── test_pep257.py
├── LICENSE                        # 许可证文件
├── package.xml                    # 包元数据与依赖，清单文件，声明功能包的各种信息，名称，编号， 
├── setup.cfg                      # 安装路径配置，配置选项，不用太关心
└── setup.py                       # 构建与安装脚本
```

功能包（Package）就是 ROS 2 中最小、最基本的 “软件单元”。
你写的所有 ROS 程序，必须放在功能包里，ROS 才能识别、编译、运行。

ROS 2 不是随便写个 .py 文件就能跑的。它需要知道：
```
这是谁写的程序？
它依赖哪些其他包？
它要编译哪些文件？
它提供哪些可执行节点？
系统怎么找到它？
```

一个合法的 ROS 2 功能包，至少包含两个文件：
package.xml告诉 ROS：
```
包名
版本
依赖了哪些库（比如 rclpy、std_msgs 等）
作者、描述
```
setup.py（Python）或 CMakeLists.txt（C++）告诉构建工具（colcon）：
```
去哪里找代码
哪些文件要安装
哪些是可执行节点
```
除此之外，你还会放：
你的节点代码（.py 或 .cpp）
```
launch 文件
消息、服务、动作定义（.msg/.srv/.action）
```

1. 新创建的功能包
![[Pasted image 20260120205723.png]]

### 功能包在终端的命令，创建流程


####  1. 先创建
创建功能包
```
ros2 pkg create  demo_python_pkg --build-type ament_python --license Apache-2.0 
```

```
ros2 pkg create --build-type ament_python --dependencies rclpy std_msgs py_package
```
ros2 pkg create创建功能包的命令
--build-type ament_python指定这是 Python 功能包
--build-type ament_cmake指定这是 C++ 功能包
--dependencies rclpy std_msgs声明依赖：
rclpy = ROS 2 Python 接口（必须）
std_msgs = 标准消息（常用）
--license Apache-2.0 ：证书


最后写包名自己起，小写、下划线分隔，如 test_pkg、demo_package


#### 2.创建可执行文件
一定要在模块主目录下，demo_python_pkg2/              # Python 模块主目录
并且，在setup.py下声明

这是告诉系统：当你执行 python_node 这个命令时，要运行哪个文件里的哪个函数。这个文件对应的是功能包内可被 ROS 2 调用的可执行节点 / 程序，

![[Pasted image 20260320173339.png|1004]]

![[Pasted image 20260320222350.png]]

3. 添加依赖，
![[Pasted image 20260320173635.png]]

4. 构建功能包
```
 colcon build  demo_python_pkg2
```
构建当前目录及子目录下的所有功能包，在哪里colcon，其他文件就在哪个主目录形成
![[Pasted image 20260320173759.png]]

多出三个文件夹，build，install，log
![[Pasted image 20260320173911.png]]

```
demo_python_pkg2/          # 工作空间根目录
├── demo_python_pkg2/            # 源码目录（放所有功能包，如 ）
├── build/          # 构建目录（编译过程文件，自动生成）存放编译过程中生成的临时文件，
├── install/        # 安装目录（核心！运行依赖的文件都在这）
└── log/            # 日志目录（编译日志）
```


build/
作用：存储编译指令、中间产物、依赖检查结果，C++ 包还会有 .o 编译目标文件、CMakeFiles 等。

```
build/
└── demo_python_pkg2/          # 对应每个功能包的构建目录
    ├── CMakeCache.txt         # 构建缓存（Python 包较少，C++ 包核心）
    ├── setup.py               # 临时生成的安装脚本（基于源码的 setup.py）
    ├── egg-info/              # Python 包的 egg 信息（依赖解析用）
    └── ament_cmake_core/      # ament 构建系统的临时配置
```

install/
这是 colcon build 的最终产物，ROS 2 能找到、运行功能包全靠这个目录，必须 source install/setup.bash 才能生效。

```
install/
├── setup.bash                 # 环境配置脚本（source 核心）
├── setup.sh                   # 适配 sh/zsh 的环境脚本
├── demo_python_pkg2/          # 对应功能包的安装目录
│   ├── lib/                   # 可执行文件、Python 模块存放处
│   │   ├── demo_python_pkg2/  # 可执行节点脚本（ros2 run 调用的入口）
│   │   │   ├── talker
│   │   │   └── listener
│   │   └── python3.10/        # Python 模块（源码被复制到这里）
│   │       └── site-packages/
│   │           ├── demo_python_pkg2/  # 你的业务代码（talker.py 等）
│   │           └── demo_python_pkg2-0.0.0-py3.10.egg-info  # 包元数据
│   ├── share/                 # 资源、配置、启动文件目录
│   │   ├── demo_python_pkg2/
│   │   │   ├── package.xml    # 复制过来的包元数据文件
│   │   │   ├── launch/        # 启动文件（.launch.py）
│   │   │   └── resource/      # 资源文件
│   │   └── ament_index/       # ament 索引（让 ros2 找到这个包）
│   └── local_setup.bash       # 单个包的环境配置
└── share/                     # 全局共享资源
    ├── colcon-core/           # colcon 构建信息
    └── ament_index/           # 所有包的索引（核心！ros2 pkg list 靠这个）
```


log/
存放每次 colcon build 的编译日志，排查编译错误时核心参考：

```plaintext
log/
├── latest/                    # 最新一次编译的日志（软链接）
└── 2026-03-20-17-50-00/       # 按时间戳命名的日志目录
    ├── build_demo_python_pkg2.log  # 单个包的编译日志
    └── colcon_build.log            # 全局编译日志
```

5. 编译后必须 source：每次新开终端，或编译完成后，都要执行
修改环境变量的终端

```bash
source install/setup.bash
```
否则 ros2 run 找不到你的节点。

##### 这是一个脚本，
1. 这个脚本把你编译的功能包的 Python 模块路径（install/demo_python_pkg/lib/python3.10/site-packages）追加到 PYTHONPATH 末尾；
让 Python 能找到你自定义包的模块（比如 import demo_python_pkg）；
```
# source 前
echo $PYTHONPATH  # 只有 ROS 2 核心路径
# source 后
source install/setup.bash
echo $PYTHONPATH  # 末尾新增：/你的工作空间/install/demo_python_pkg/lib/python3.10/site-packages
```
2.修改方式：把你编译的功能包的可执行脚本路径（install/demo_python_pkg/lib/demo_python_pkg）追加到 PATH 末尾；
作用：让系统能找到 entry_points 生成的可执行脚本（比如 python_node），ros2 run 本质是通过这个路径找脚本；
```
# source 前
which python_node  # 输出：找不到
# source 后
which python_node  # 输出：/你的工作空间/install/demo_python_pkg/lib/demo_python_pkg/python_node
```

3. AMENT_PREFIX_PATH（ROS 2 功能包索引路径）
修改方式：把你编译的功能包的安装根路径（install/demo_python_pkg）追加到 AMENT_PREFIX_PATH；
作用：ROS 2 核心工具（ros2 pkg/ros2 run）靠这个变量识别 “有哪些已安装的功能包”；

```
# source 前
ros2 pkg list | grep demo_python_pkg  # 输出：空
# source 后
ros2 pkg list | grep demo_python_pkg  # 输出：demo_python_pkg
```

#### install/下的文件运行代码

当这个模块已经导入到环境变量中，相当于，电脑已经有了一个瑞士军刀，想要运行的时候就能这样子运行
```
ros2 run demo_python_pkg python_node
```

对应的python文件是最终生成的文件，，install/demo_python_pkg/lib/demo_python_pkg/ 目录：可执行命令脚本目录，存放 entry_points 生成的启动脚本，ros2 run 实际调用的是这里的文件；

install/demo_python_pkg/lib/python3.10/site-packages/demo_python_pkg/python_node_pkg.py：源码本体，是你写的节点代码，被安装到 Python 环境中；


### 2.4工作空间，workspace

一个完整的机器人项目往往由多个不同的功能模块组成，所以就需要对多个功能包进行组合
Workspace---即工作空间，解决这个问题
ROS 2 开发者社区约定了工作空间（workspace） 这一多功能包管理规范，成为 ROS 2 多包组合开发的基础标准。

![[Pasted image 20260322213427.png]]
![[Pasted image 20260322213933.png]]

####  三、工作空间完整实操：创建→移入功能包→构建
本次实操基于VS Code集成终端完成，全程使用Linux命令，步骤清晰且可复现，核心要求：**所有操作需围绕工作空间目录规范执行**。

#####  步骤1：创建工作空间主目录及src子目录
使用`mkdir -p`命令**递归创建**目录（`-p`参数可自动创建上级目录，避免目录不存在的报错），命令格式及示例如下：
######  命令格式
```bash
mkdir -p 工作空间主目录路径/src
```
######  实操示例（创建名为ros2_ws的工作空间，存放在用户主目录）
```bash
mkdir -p ~/ros2_ws/src
```
执行后，在`~/ros2_ws/`下会生成空的`src`目录，这是工作空间的基础框架。

#####  步骤2：将已有功能包移入src目录
将此前开发的所有功能包（如CPP功能包、Python功能包）通过`mv`命令移动到工作空间的`src`目录，**这是工作空间使用的关键前提**（所有功能包必须在src下，否则colcon build无法扫描到）。
######  命令格式
```bash
mv 原有功能包路径 工作空间src目录路径
```
######  实操示例（将当前目录下的cpp_pkg、python_pkg移入ros2_ws的src）
```bash
mv ./cpp_pkg ./python_pkg ~/ros2_ws/src/
```
**验证**：执行`ls ~/ros2_ws/src/`，可看到cpp_pkg、python_pkg两个功能包，说明移入成功。

#####  步骤3：清理旧的编译文件（关键前置操作）
若此前在功能包原目录执行过`colcon build`，功能包内/同级会残留`build`、`install`、`log`文件夹，这些旧文件会干扰工作空间的构建，需**彻底删除**。
######  命令格式（删除单个目录）
```bash
rm -rf 旧编译文件目录路径
```
######  实操示例（删除功能包原目录的旧build、install、log）
```bash
rm -rf ./build ./install ./log
```
**注意**：`rm -rf`为强制删除命令，使用时需确认路径，避免误删源码文件。

#####  步骤4：进入工作空间主目录，执行整体构建
**核心要求**：必须**切换到工作空间主目录**（而非src目录、功能包目录）执行`colcon build`，否则会导致编译产物生成在错误目录，再次造成文件混乱。
######  实操命令（分步）
1. 切换到工作空间主目录：
```bash
cd ~/ros2_ws/
```
2. 执行构建命令：
```bash
colcon build
```
######  构建过程与结果
1. 执行`colcon build`后，命令会**自动扫描src目录下的所有功能包**，依次进行编译；
2. 构建完成后，工作空间主目录下会**自动生成**`build`、`install`、`log`三个文件夹，与src目录同级，实现了源码与编译产物的分离；
3. 功能包的可执行文件、环境变量等会生成在`install`目录下，后续运行功能包需先加载该目录的环境变量。

#####  步骤5：加载工作空间环境变量（运行功能包必备）
ROS 2的功能包运行依赖环境变量，工作空间构建后，需加载`install`目录下的`setup.bash`文件，让系统识别当前工作空间的功能包。
######  命令格式（bash终端）
```bash
source install/setup.bash
```
**注意**：每次新开终端运行工作空间的功能包时，都需要执行该命令；若想永久加载，可将该命令添加到`~/.bashrc`文件中。

####  四、工作空间优化构建1：单个功能包精准构建（--packages-select参数）
工作空间的核心优势之一是支持**单个功能包独立构建**，通过`colcon build`的`--packages-select`（可简写为`--packages-select`）参数，指定需要构建的功能包名，无需编译src下的所有包，大幅提升修改后的构建效率。

#####  1. 核心命令格式
```bash
colcon build --packages-select 功能包名1 功能包名2  # 可同时指定多个包
```
#####  2. 实操示例
在工作空间主目录`~/ros2_ws/`下，仅构建python_pkg功能包：
```bash
colcon build --packages-select python_pkg
```
#####  3. 执行效果
命令仅会扫描并编译指定的python_pkg，其他功能包（如cpp_pkg）不会被构建，构建时间大幅缩短，适合开发中仅修改单个功能包的场景。

#####  4. 注意事项
- 功能包名必须**与src目录下的功能包文件夹名完全一致**，否则会提示“找不到功能包”；
- 若指定的功能包依赖其他功能包，`colcon build`会**自动先构建被依赖的功能包**，再构建指定包，无需手动控制顺序。

####  五、工作空间优化构建2：通过package.xml配置依赖，控制构建顺序
当项目中存在**包间依赖**（如Python功能包依赖CPP功能包的接口、函数）时，若并行构建会出现“找不到依赖包文件”的编译错误，此时需通过修改功能包的**package.xml清单声明文件**配置依赖关系，让`colcon build`自动识别依赖，按“被依赖包→依赖包”的顺序编译，从根源解决依赖编译问题。

#####  1. package.xml的核心作用
package.xml是ROS 2功能包的**清单声明文件**，存放功能包的基本信息（包名、版本、作者）、依赖关系、构建工具等核心配置，`colcon build`会通过该文件识别包间依赖，控制构建顺序。

#####  2. 配置依赖的核心步骤（以Python包依赖CPP包为例）
假设python_pkg依赖cpp_pkg，需在python_pkg的package.xml中添加对cpp_pkg的依赖声明，步骤如下：
1. 打开python_pkg的package.xml文件：
```bash
cd ~/ros2_ws/src/python_pkg/
gedit package.xml  #系统自带的文本编辑器 gedit
```
2. 在文件中添加**构建依赖**和**执行依赖**声明（核心代码）：
```xml
<!-- 构建依赖：编译python_pkg时需要cpp_pkg -->
<build_depend>cpp_pkg</build_depend>
<!-- 执行依赖：运行python_pkg时需要cpp_pkg -->
<exec_depend>cpp_pkg</exec_depend>
```
3. 保存并关闭文件，返回工作空间主目录。

#####  3. 构建效果
在工作空间主目录执行`colcon build`（或精准构建python_pkg）时，`colcon build`会通过package.xml识别到python_pkg依赖cpp_pkg，**自动先编译cpp_pkg，再编译python_pkg**，避免因依赖未编译导致的“文件缺失”“接口未定义”等编译错误。

#####  4. 通用依赖配置原则
- 若A包在**编译阶段**需要B包，添加`<build_depend>B包名</build_depend>`；
- 若A包在**运行阶段**需要B包，添加`<exec_depend>B包名</exec_depend>`；
- 多数场景下，包间依赖需同时配置构建依赖和执行依赖，确保编译和运行都能识别依赖。


### 2.5.1

```python
# 定义一个类：PersonNode（人节点，借鉴ROS2节点的命名风格）
class PersonNode:

    # 构造方法/初始化方法：创建对象时自动调用
    # self：代表当前实例对象本身，必须作为第一个参数
    # name: str：指定name为字符串类型，age: int指定age为整数类型
    # -> None：表示该方法没有返回值
    def __init__(self, name: str, age: int) -> None:
        # 给当前对象绑定属性：姓名，self.name属性的名字，name属性的值
        #这里的 -> None 是 Python 的类型注解（Type Hint），专门用来标注这个函数执行完之后，不会返回任何值。
        self.name = name
        # 给当前对象绑定属性：年龄
        self.age = age

    # 定义成员方法：吃饭
    # food_name: 传入要吃的食物名称
    def eat(self, food_name: str):
        # 格式化输出：打印姓名、年龄、正在吃的食物
        print(f"我叫{self.name},今年{self.age}岁,我现在正在吃{food_name}")
        
#最终给这个类添加了两个属性，一个方法
# 1. 实例化对象：根据PersonNode类创建一个具体的人
# 传入参数：姓名="法外狂徒张三", 年龄=18
node = PersonNode("法外狂徒张三", 18)

# 2. 调用对象的eat方法，传入食物"鱼香肉丝"
node.eat("鱼香肉丝")
```

name：只是函数里的局部变量，方法一结束就消失。
self.name：是绑定在对象身上的属性，只要对象活着，它就一直存在。

因为 self 代表当前这个对象本身。把传进来的参数 name，存到当前对象里，变成它的一个属性。
对象创建后，属性一直存在
类里所有方法都能访问
外部也能访问 node.name

```python
# 从 demo_python_pkg 功能包的 person_node 模块中导入 PersonNode 父类
from demo_python_pkg.person_node import PersonNode

# 定义 WriterNode 类，继承自 PersonNode
# 继承意味着：WriterNode 拥有 PersonNode 所有的属性和方法（比如 name、age、eat()）
class WriterNode(PersonNode):

    # 子类的构造初始化方法
    # 多了一个参数 book：代表作家写的书
    def __init__(self, name: str, age: int, book: str) -> None:
        # super() 表示调用父类（PersonNode）的 __init__ 方法，不然父类的属性没有赋值，就会报错
        # 把 name 和 age 传给父类，让父类去初始化这两个属性所以一定要初始化父类的参数，
        super().__init__(name, age)

        # 打印提示，标识子类构造函数被执行
        print('WriterNode 的 __init__ 函数被调用了')

        # 给当前 WriterNode 对象新增一个属性：book（代表作）
        self.book = book

# 主函数，程序入口
def main():
    # 创建 WriterNode 对象，传入姓名、年龄、书名
    # 会先执行父类 PersonNode 的 __init__，再执行子类 WriterNode 的 __init__
    node = WriterNode('法外狂徒张三', 18, '论快速入狱')

    # 调用从父类 PersonNode 继承来的 eat() 方法
    node.eat('鱼香肉丝')

# Python 标准运行入口
if __name__ == '__main__':
    main()
```

#### 让PersonNode继承Node的所有方法和属性
原PersonNode类不能使用ros的方法，
![[Pasted image 20260323160101.png]]


继承后
```python
# 导入 ROS2 的 Python 核心库 rclpy
import rclpy

# 从 rclpy 的 node 模块中导入 Node 类（所有 ROS2 节点都要继承它）
from rclpy.node import Node

# 定义 PersonNode 类，继承自 ROS2 的 Node 节点
# 这意味着 PersonNode 是一个标准的 ROS2 节点
class PersonNode(Node):

    # 构造函数：初始化节点
    # node_name: 给 ROS2 节点起的名字（比如 "person_node"）
    # name: 人物名字
    # age: 人物年龄
    def __init__(self, node_name: str, name: str, age: int) -> None:
        # 调用父类 Node 的构造函数，把节点名传给 ROS2
        # 这一步是必须的，否则节点无法在 ROS2 中注册
        super().__init__(node_name)

        # 把外部传入的 age 保存为当前对象的属性
        self.age = age

        # 把外部传入的 name 保存为当前对象的属性
        self.name = name

    # 定义一个方法：吃饭
    # food_name：要吃的食物名称
    def eat(self, food_name: str):
        # 使用 ROS2 节点自带的日志器输出信息
        # 等价于 print，但 ROS2 推荐用 get_logger()
        self.get_logger().info(f'我叫{self.name},今年{self.age}岁，我现在正在吃{food_name}')

def main():
    rclpy.init()#要先初始化这个节点，上下文，让
    node = PersonNode('person_node', '法外狂徒张三', '18')
    node.eat('鱼香肉丝')
    rclpy.spin(node)#运行节点收集他的信息
    rclpy.shutdown()#停止
    
# Python 标准写法：只有直接运行这个文件时，才执行 main 函数
if __name__ == '__main__':
    main()
```

### 2.5.3 多线程与回调函数Python

单纯多线程执行后，若用 “轮询” 判断任务是否完成，会造成 CPU 资源浪费；
**回调函数**是最优解：将后续**处理函数**作为参数传入多线程任务函数，任务执行完成后自动调用回调函数，实现 “任务结束即处理”。

这是一个用 Python 多线程同时下载 3 个小说文本，下载完自动调用回调函数打印结果的示例。


```python
# 导入 threading 模块，用于创建和管理多线程
import threading

# 导入 requests 模块，用于发送 HTTP 请求，下载网页或文件内容
import requests

# 定义一个下载类 Download，封装下载相关功能
class Download:

    # 定义真正执行下载任务的方法
    # self：类的实例自身
    # url：要下载的网络地址
    # callback：下载完成后要调用的回调函数
    def download(self, url, callback):
        # 打印当前线程的编号，以及开始下载的提示信息
        print(f'线程:{threading.get_ident()} 开始下载：{url}')

        # 使用 requests.get 发送 GET 请求，
        response = requests.get(url)

        # 设置响应内容的编码为 utf-8，防止中文乱码，获取 url 对应的内容，让原本就是中文的内容能被正确显示（不出现乱码）程序需要知道 获取的串字节该按什么规则翻译成文字”
        response.encoding = 'utf-8'

        # 下载完成后，调用传入的回调函数
        # 把 url 和下载到的文本内容 response.text 传给回调函数
        callback(url, response.text)

    # 定义启动下载的方法，作用是创建新线程并开始下载
    # self：实例自身
    # url：下载地址
    # callback：下载完成后要执行的回调函数
    def start_download(self, url, callback):
        # 创建一个线程对象，指定线程要做的是download方法
        # target=self.download 表示线程要执行的函数是 download 方法
        # args=(url, callback) 表示给 download 方法传递的参数
        thread = threading.Thread(target=self.download, args=(url, callback))

        # 启动线程，线程开始运行，执行 download 方法
        thread.start()

# 定义下载完成后的回调函数
# 这个函数会在每个文件下载完毕后被自动调用
# url：下载的地址
# result：下载得到的文本内容
def download_finish_callback(url, result):
    # 打印下载完成信息：URL、总字数、内容前5个字符
    print(f'{url}下载完成,共：{len(result)}字,内容为：{result[:5]}...')

# 主函数，程序入口
def main():
    # 创建 Download 类的实例对象
    d = Download()

    # 启动第1个下载任务：下载 novel1.txt
    # 传入下载地址，并指定回调函数为 download_finish_callback
    d.start_download('http://localhost:8000/novel1.txt', download_finish_callback)

    # 启动第2个下载任务：下载 novel2.txt
    d.start_download('http://localhost:8000/novel2.txt', download_finish_callback)

    # 启动第3个下载任务：下载 novel3.txt
    d.start_download('http://localhost:8000/novel3.txt', download_finish_callback)

# 判断是否是直接运行本文件，如果是则执行 main 函数
if __name__ == '__main__':
    main()
```


```
# 调用这三行代码时，主线程的执行过程：
d.start_download('novel1.txt', ...)  # 1. 创建线程1 → 启动（线程1后台跑）→ 立刻返回
d.start_download('novel2.txt', ...)  # 2. 创建线程2 → 启动（线程2后台跑）→ 立刻返回
d.start_download('novel3.txt', ...)  # 3. 创建线程3 → 启动（线程3后台跑）→ 立刻返回
```






## 附录补充知识


| APT | 应用程序接口 |
| --- | ------ |
|     |        |
|     |        |
|     |        |


ament 是 ROS 2 新一代的构建、编译、打包、测试工具体系
ament_python：Python 功能包用




















