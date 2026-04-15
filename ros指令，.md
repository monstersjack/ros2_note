---
标题: ros指令，
创建时间: 2025-12-28
修改时间: 2026-04-14
---

## ros指令
```

ros2 node list  #查看节点列表

# 查看/turtlesim节点的详细信息，包括发布、订阅的话题
ros2 node info /turtlesim
```

## ROS 2  主命令全解析

ROS 2 把所有功能都统一到 `ros2` 这个主命令下，格式为：
```bash
ros2 <子命令> [参数]
```
比如 `ros2 run`、`ros2 topic` 都是子命令，每个子命令还有自己的二级子命令（比如 `ros2 topic list`、`ros2 topic echo`）。

---

###  三、ROS 2 核心高频命令汇总（新手必背）
| 功能场景           | ROS 2 核心命令                       | 对应 ROS 1 命令          |
| -------------- | -------------------------------- | -------------------- |
| 启动单个节点         | `ros2 run <包名> <节点名>`            | `rosrun`             |
| 启动多个节点（launch） | `ros2 launch <包名> <启动文件>`        | `roslaunch`          |
| 查看运行节点         | `ros2 node list`                 | `rosnode list`       |
| 查看节点详情         | `ros2 node info <节点名>`           | `rosnode info`       |
| 查看话题列表         | `ros2 topic list`                | `rostopic list`      |
| 实时打印话题数据       | `ros2 topic echo <话题名>`          | `rostopic echo`      |
| 手动发布话题数据       | `ros2 topic pub <话题名> <接口> <参数>` | `rostopic pub`       |
| 查看消息结构         | `ros2 interface show <接口名>`      | `rosmsg show`        |
| 查看包下的可执行节点     | `ros2 pkg executables <包名>`      | `rospack plugins`    |
| 环境诊断排查         | `ros2 doctor` / `ros2 wtf`       | 无对应                  |
| 录制/回放数据        | `ros2 bag record/play`           | `rosbag record/play` |

---

###  二、逐行解释所有子命令（按终端顺序）
####  1. `action`：动作通信相关命令
**作用**：ROS 2 中「动作（Action）」通信的专用工具，用于处理**耗时较长、可中途取消、有反馈**的任务（比如机械臂运动、导航）。
- 核心子命令：
  ```bash
  ros2 action list          # 列出当前系统中所有动作话题
  ros2 action info <动作名> # 查看动作的类型、服务端/客户端信息
  ros2 action send_goal <动作名> <消息内容> # 手动发送动作目标
  ```
- 实战场景：给导航节点发送「从A点到B点」的目标，同时接收进度反馈。

---

####  2. `bag`：数据录制与回放命令
**作用**：ROS 2 的「数据记录仪」，相当于 ROS 1 的 `rosbag`，用于录制/回放话题数据，离线调试传感器、算法。
- 核心子命令：
  ```bash
  ros2 bag record <话题名>  # 录制指定话题的数据到.bag文件
  ros2 bag play <文件名>    # 回放录制的bag数据，复现场景
  ros2 bag info <文件名>    # 查看bag文件的话题、时长、大小等信息
  ```
- 实战场景：录制机器人传感器数据，回放到电脑上复现问题，不用真机调试。

---

####  3. `component`：组件化节点相关命令
**作用**：ROS 2 「组件（Component）」的管理工具，用于将多个节点打包到同一个进程中运行，提升性能（适合嵌入式、多节点场景）。
- 核心子命令：
  ```bash
  ros2 component list       # 列出当前运行的组件容器和组件
  ros2 component load <容器ID> <组件名> # 动态加载组件到容器
  ```
- 扩展：组件化可以减少节点间通信开销，适合资源受限的机器人。

---

####  4. `daemon`：后台守护进程管理命令
**作用**：管理 ROS 2 的后台守护进程（`ros2 daemon`），负责节点发现、状态缓存，提升命令响应速度。
- 核心子命令：
  ```bash
  ros2 daemon start   # 启动守护进程
  ros2 daemon stop    # 停止守护进程
  ros2 daemon status  # 查看守护进程状态
  ```
- 常见用法：当 `ros2 node list` 显示异常时，执行 `ros2 daemon stop && ros2 daemon start` 重置。

---

####  5. `doctor`：ROS 2 环境诊断工具
**作用**：ROS 2 的「系统体检工具」，自动检查环境配置、网络、依赖、节点状态等问题，排查故障神器。
- 核心用法：
  ```bash
  ros2 doctor  # 一键诊断所有问题，输出错误/警告
  ```
- 别名：终端里写的 `wtf` 就是 `doctor` 的快捷别名，输入 `ros2 wtf` 效果完全一样！
- 实战场景：装完 ROS 2 环境异常、节点找不到、通信失败时，第一时间用它排查。

---

####  6. `interface`：接口信息查看工具
**作用**：查看 ROS 2 所有「接口」的信息，包括**消息（Message）、服务（Service）、动作（Action）**的结构定义，相当于 ROS 1 的 `rosmsg`/`rossrv`。
- 核心子命令：
  ```bash
  ros2 interface show <接口名>  # 查看接口的字段结构（比如geometry_msgs/msg/Twist）
  ros2 interface list           # 列出系统中所有接口
  ```
- 实战场景：写代码前，先查清楚消息的字段，避免写错参数。

---

####  7. `launch`：启动文件运行命令
**作用**：运行 ROS 2 的启动文件（`.launch.py`/`.launch.xml`），一次性启动多个节点，相当于 ROS 1 的 `roslaunch`。
- 核心用法：
  ```bash
  ros2 launch <包名> <启动文件名>  # 比如ros2 launch turtlesim multisim.launch.py
  ```
- 扩展：启动文件可以配置节点参数、话题重映射、环境变量，是项目部署的核心工具。

---

####  8. `lifecycle`：生命周期节点管理命令
**作用**：管理 ROS 2 「生命周期节点（Lifecycle Node）」的状态（未配置→激活→停用等），用于需要严格状态控制的节点（比如传感器驱动）。
- 核心子命令：
  ```bash
  ros2 lifecycle list <节点名>  # 查看节点的生命周期状态
  ros2 lifecycle set <节点名> <状态> # 手动切换节点状态（比如activate）
  ```

---

####  9. `multicast`：组播网络调试命令
**作用**：调试 ROS 2 的 DDS 组播通信，用于排查节点发现失败、跨机器通信异常等网络问题。
- 核心用法：
  ```bash
  ros2 multicast receive  # 监听组播包
  ros2 multicast send    # 发送测试组播包
  ```
- 实战场景：两台机器人通信时，用它测试网络是否通。

---

####  10. `node`：节点管理命令（最常用！）
**作用**：管理 ROS 2 中所有运行的节点，相当于 ROS 1 的 `rosnode`。
- 核心子命令：
  ```bash
  ros2 node list          # 列出当前所有运行的节点（最常用！）
  ros2 node info <节点名> # 查看节点的详细信息：发布/订阅的话题、服务、动作
  ros2 node list --all    # 列出所有节点（包括隐藏节点）
  ```
- 实战场景：你之前用的 `ros2 node list /turtlesim` 就是这个命令，用来确认节点是否正常启动。

---

####  11. `param`：参数管理命令
**作用**：管理 ROS 2 节点的参数（比如节点配置、阈值、坐标等），相当于 ROS 1 的 `rosparam`。
- 核心子命令：
  ```bash
  ros2 param list <节点名>  # 列出节点的所有参数
  ros2 param get <节点名> <参数名> # 获取参数值
  ros2 param set <节点名> <参数名> <值> # 动态修改参数
  ```
- 实战场景：不用改代码，直接修改海龟的背景颜色：
  ```bash
  ros2 param set /turtlesim background_r 255
  ```

---

####  12. `pkg`：功能包管理命令
**作用**：管理 ROS 2 的功能包（Package），相当于 ROS 1 的 `rospack`。
- 核心子命令：
  ```bash
  ros2 pkg list           # 列出系统中所有安装的功能包
  ros2 pkg executables <包名> # 列出包下所有可执行节点（你之前找海龟节点用的就是这个！）
  ros2 pkg prefix <包名>  # 查看包的安装路径
  ```
- 实战场景：你之前输入的 `ros2 pkg executables turtlesim`，就是用它查到了 `turtlesim_node`/`turtle_teleop_key` 两个节点。

---

####  13. `plugin`：插件管理命令
**作用**：管理 ROS 2 的插件（Plugin），用于查看系统中加载的插件信息，多用于导航、MoveIt2 等框架。
- 核心子命令：
  ```bash
  ros2 plugin list  # 列出所有插件
  ```

---

####  14. `run`：节点启动命令（最常用！）
**作用**：启动单个 ROS 2 节点，相当于 ROS 1 的 `rosrun`，是你最常用的命令之一。
- 固定格式：
  ```bash
  ros2 run <包名> <节点名> [参数]
  ```
- 你之前的报错就是因为只写了包名 `turtlesim`，没写节点名！正确用法：
  ```bash
  ros2 run turtlesim turtlesim_node    # 启动小海龟界面
  ros2 run turtlesim turtle_teleop_key # 启动键盘控制
  ```
- 扩展：可以加 `--ros-args` 传递ROS参数，比如重映射话题。

---

####  15. `security`：安全通信相关命令
**作用**：ROS 2 安全通信（SROS 2）的管理工具，用于生成加密证书、配置安全策略，适合工业机器人、无人车等安全要求高的场景。
- 核心子命令：
  ```bash
  ros2 security create_key  # 生成安全密钥
  ```

---

####  16. `service`：服务通信相关命令
**作用**：ROS 2 「服务（Service）」通信的工具，用于处理**请求-响应式**的同步通信（比如拍照、设置参数），相当于 ROS 1 的 `rosservice`。
- 核心子命令：
  ```bash
  ros2 service list          # 列出所有服务
  ros2 service call <服务名> <接口名> <参数> # 手动调用服务
  ```
- 实战场景：给海龟节点发服务，清空屏幕：
  ```bash
  ros2 service call /clear std_srvs/srv/Empty
  ```

---

####  17. `topic`：话题通信相关命令（核心！）
**作用**：ROS 2 「话题（Topic）」通信的工具，用于处理**异步、流式**的数据传输（比如传感器数据、速度指令），相当于 ROS 1 的 `rostopic`，也是你视频里学的核心命令。
- 核心子命令：
  ```bash
  ros2 topic list          # 列出所有话题（最常用）
  ros2 topic info <话题名> # 查看话题的类型、发布者/订阅者
  ros2 topic echo <话题名> # 实时打印话题数据（比如海龟位姿）
  ros2 topic pub <话题名> <接口名> <参数> # 手动发布话题数据（控制海龟运动）
  ros2 topic hz <话题名>   # 查看话题的发布频率
  ```
- 实战场景：你视频里学的「查看海龟位姿、发速度指令」，全是这个命令的子命令。

---

####  18. `wtf`：`doctor` 的快捷别名
**作用**：完全等同于 `ros2 doctor`，是 ROS 2 给的「吐槽式」快捷命令，输入 `ros2 wtf` 一键诊断环境问题，新手友好。

---

## ros2 node命令解析

### 导入cpp的依赖包

`/opt/ros/humble/include/**`
![[Pasted image 20260414165851.png]]


### ros2 node info /cpp
查看节点信息，==订阅，发布，服务列表==
![[Pasted image 20260117204140.png]]


## 其他知识


### **软件包 / 节点 / 话题** 的区别（ROS2 必懂核心）

####  一、一句话区分
- **软件包（Package）** = **工具箱**
- **节点（Node）** = **工具/机器人的一个功能模块**
- **话题（Topic）** = **工具之间说话的通道**

---

####  二、详细解释（最容易记）
####  1. 软件包（Package）
**是什么**
- 一个**文件夹**，里面装着代码、配置、节点、话题……
- 是 ROS2 里**最小的功能单位**

**例子**
- `turtlesim` 就是一个**软件包**
- 里面装了：小海龟显示、控制、服务等所有东西

**你可以理解**
**软件包 = 一整套工具的盒子**

---

####  2. 节点（Node）
**是什么**
- 软件包里**一个独立运行的程序/功能**
- 一个机器人 = 很多节点组成

**例子**
- `turtlesim_node` 小海龟界面节点
- `turtle_teleop_key` 键盘控制节点

**特点**
- 节点是**独立运行**的
- 一个节点负责一个功能（不混乱）

**你可以理解**
**节点 = 盒子里的一个工具/一个功能模块**

---

####  3. 话题（Topic）
**是什么**
- 节点之间**传递数据的通道**
- 发布 —— 订阅 模式

**例子**
- `/turtle1/cmd_vel` 速度话题
- `/turtle1/pose` 位置话题

**你可以理解**
**话题 = 工具之间说话的电话线/聊天窗口**


### 总比喻与核心定义汇总
以**小区**为整体机器人系统，对节点、话题、发布者、订阅者、服务进行统一比喻与定义，方便记忆与理解。

#### 节点（Node）定义与详细解释
- **生活化定义**：节点 = 小区里的人 / 智能设备
- **正式概念解释**：节点是机器人系统（ROS/ROS2）中**最小的功能执行单元**，一个节点对应一个独立的功能程序，负责完成某一项具体任务，多个节点协同工作构成完整机器人系统。
- **补充说明**：小区中的住户、物业、监控设备、广播设备等各司其职，对应机器人系统中不同功能的节点，如传感器节点、控制节点、显示节点等，彼此独立又可相互通信。

#### 话题（Topic）定义与详细解释
- **生活化定义**：话题 = 小区广播 / 公告栏 / 专用广播频道
- **正式概念解释**：话题是节点间进行**异步单向通信**的**数据传输通道**，是一种命名的消息传输载体，用于持续传递各类数据流。
- **核心特点**
  1. 专属通道：每个话题对应一类固定数据，如位置数据、速度指令、小说文本，互不干扰。
  2. 单向传输：数据仅从发布者流向订阅者，无反向反馈。
  3. 一对多传输：一个话题可被多个订阅者同时监听。
  4. 异步无响应：发送数据后无需等待接收方回复，适合连续数据流传输。

#### 发布者（Publisher）定义与详细解释
- **生活化定义**：发布者 = 广播员 / 在广播频道发言的人
- **正式概念解释**：发布者是**绑定在特定话题上的通信端口**，由节点创建，唯一作用是向对应话题持续发送结构化消息数据。
- **核心特点**
  1. 只发不收：仅负责向外推送数据，不接收任何反馈信息。
  2. 无需关注接收方：无论是否有订阅者监听，都会按规则持续发送数据。
  3. 绑定话题：一个发布者仅对应一个话题，不能同时向多个话题发消息。
  4. 持续发送：适合定时、循环发送传感器数据、状态信息等连续数据。

#### 订阅者（Subscriber）定义与详细解释
- **生活化定义**：订阅者 = 听广播的人 / 锁定频道收听消息的住户
- **正式概念解释**：订阅者是节点创建的、用于**监听指定话题消息**的通信端口，会自动接收对应话题上的所有数据并触发回调处理。
- **核心特点**
  1. 只收不发：仅接收话题数据，不向话题发送任何内容。
  2. 按话题匹配：只需指定话题名称即可接收数据，无需关心数据来源节点。
  3. 多对一兼容：多个订阅者可同时监听同一个话题，实现数据共享。
  4. 被动接收：有数据发布时才会接收，无数据时处于等待状态。

#### 服务（Service）定义与详细解释
- **生活化定义**：服务 = 打电话 / 一对一对话 / 点对点问答
- **正式概念解释**：服务是节点间**同步双向通信**的机制，包含客户端与服务端，采用请求-响应模式，一次请求对应一次响应，完成单次交互任务。
- **核心特点**
  1. 双向通信：客户端发送请求，服务端接收后返回响应，数据双向流动。
  2. 同步阻塞：客户端必须等待服务端响应后才能继续执行后续操作。
  3. 一对一交互：一次服务调用仅对应一个客户端与一个服务端。
  4. 单次执行：适合触发一次性动作、查询状态、获取计算结果等非连续任务。


### 我以小海龟（turtlesim）为案例，整理了 软件包 / 节点 / 话题 / 发布者 / 订阅者 / 服务 的对应关系和实际场景，



#### 1. 软件包（Package）：小海龟的 “完整工具箱”



* **对应小海龟场景**：`turtlesim` 就是 ROS2 官方提供的一个 **软件包**

* **包含内容**：


  * 可执行程序（节点）：`turtlesim_node`（小海龟界面）、`turtle_teleop_key`（键盘控制）

  * 配置文件、消息类型、服务定义等所有和小海龟相关的资源

* **核心作用**：将小海龟的所有功能打包成一个独立文件夹，方便安装、运行和复用

* **类比**：装着 “小海龟玩具全套零件” 的盒子

#### 2. 节点（Node）：小海龟的 “独立功能模块”



* **场景 1：显示节点&#x20;**`turtlesim_node`


  * 功能：启动小海龟的可视化界面，显示小海龟和背景

  * 运行命令：`ros2 run turtlesim turtlesim_node`

  * 角色：负责 “展示画面” 的独立程序

* **场景 2：键盘控制节点&#x20;**`turtle_teleop_key`


  * 功能：监听键盘按键（上下左右），生成控制指令

  * 运行命令：`ros2 run turtlesim turtle_teleop_key`

  * 角色：负责 “接收键盘输入” 的独立程序

* **核心特点**：


  * 两个节点独立运行，关闭其中一个不影响另一个（比如关了键盘控制，小海龟界面仍在）

  * 一个节点只负责一个核心功能，分工明确

* **类比**：工具箱里的 “显示屏” 和 “遥控器” 两个独立工具

#### 3. 话题（Topic）：小海龟的 “指令传递通道”



* **对应小海龟场景**：`/turtle1/cmd_vel`（速度控制话题）

* **核心作用**：连接 `turtle_teleop_key`（键盘节点）和 `turtlesim_node`（显示节点），传递 “速度指令” 数据

* **数据类型**：`geometry_msgs/msg/Twist`（包含线速度、角速度）

* **类比**：遥控器和显示屏之间的 “无线信号通道”，专门用来传控制指令

#### 4. 发布者（Publisher）：小海龟的 “指令发送方”



* **对应小海龟场景**：`turtle_teleop_key` 节点是 **发布者**

* **行为逻辑**：


  * 当你按键盘 “上箭头” 时，节点生成 “线速度 0.2m/s，角速度 0rad/s” 的消息

  * 通过 `/turtle1/cmd_vel` 话题，持续将指令 “发布” 出去（不管有没有节点接收）

* **核心特点**：只负责 “发消息”，不关心谁接收、是否接收成功

* **类比**：遥控器上的 “信号发射器”，按按键就往外发指令

#### 5. 订阅者（Subscriber）：小海龟的 “指令接收方”



* **对应小海龟场景**：`turtlesim_node` 节点是 **订阅者**

* **行为逻辑**：


  * 主动 “订阅” `/turtle1/cmd_vel` 话题，持续监听该话题上的消息

  * 收到 “线速度 0.2m/s” 的指令后，驱动界面里的小海龟向前移动

* **核心特点**：只负责 “收消息”，不关心消息是谁发的

* **类比**：小海龟玩具上的 “信号接收器”，收到指令就执行动作

#### 6. 小海龟话题通信完整流程（一句话串起来）

`turtle_teleop_key` 节点（发布者）→ 通过 `/turtle1/cmd_vel` 话题（通道）→ 发送速度指令 → `turtlesim_node` 节点（订阅者）接收指令 → 驱动小海龟移动

#### 7. 服务（Service）：小海龟的 “一次性请求响应”



* **对应小海龟场景**：`/spawn`（生成新海龟）、`/kill`（删除海龟）、`/clear`（清空轨迹）

* **场景示例：生成新海龟**


  * 客户端：终端输入命令 `ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.0, name: 'turtle2'}"`

  * 服务端：`turtlesim_node` 节点接收请求，在坐标 (2.0, 2.0) 生成名为 `turtle2` 的新海龟，并返回 “成功” 响应

* **核心区别于话题**：


  * 双向通信：必须等待响应（发布订阅是单向，发完不管）

  * 一次性：请求一次，响应一次（话题是持续通信）

  * 一对一：一个请求对应一个响应（话题是一对多）

* **类比**：你（客户端）向小海龟玩具（服务端）说 “再变出一只海龟”，玩具执行后告诉你 “变好了”，是一次性的问答互动




## 其他

run`启动节点时可直接加参数（如`ros2 run turtlesim turtlesim_node --ros-args -p background_r:=255`

### 一、初始化相关函数
### 1. rclpy.init()
- 作用：初始化 ROS 2 客户端库，必须最先调用
- 用法：
```python
rclpy.init(args=args)
```

### 2. rclpy.ok()
- 作用：判断 ROS 2 系统是否正常运行（是否已初始化、未关闭）
- 常用于循环条件判断

---

### 二、创建节点相关函数
### 1. Node.__init__()
- 作用：构造节点，设置节点名称
- 用法：
```python
super().__init__("节点名称")
```

### 2. self.create_timer()
- 作用：创建定时器（可选）
```python
self.create_timer(周期秒数, 回调函数)
```

### 3. self.create_subscription()
- 作用：创建订阅者
```python
self.create_subscription(消息类型, 话题名, 回调函数, 队列长度)
```

### 4. self.create_publisher()
- 作用：创建发布者
```python
self.create_publisher(消息类型, 话题名, 队列长度)
```

### 5. self.create_service()
- 作用：创建服务端
```python
self.create_service(服务类型, 服务名, 回调函数)
```

### 6. self.create_client()
- 作用：创建客户端
```python
self.create_client(服务类型, 服务名)
```

---

### 三、循环运行相关函数
### 1. rclpy.spin(node)
- 作用：让节点进入阻塞式循环，处理回调（订阅、服务、定时器）
- 程序会停在这里，直到 Ctrl+C

### 2. rclpy.spin_once(node)
- 作用：只执行一次回调处理，非阻塞
- 常用于手动循环

### 3. self.get_logger().info()
- 作用：打印日志
```python
self.get_logger().info("信息内容")
```

---

### 四、销毁节点相关函数
### 1. node.destroy_node()
- 作用：显式销毁节点，释放资源
- 必须在 shutdown 之前调用

### 2. self.destroy_timer(timer)
- 作用：销毁单个定时器

### 3. self.destroy_publisher(pub)
- 作用：销毁发布者

### 4. self.destroy_subscription(sub)
- 作用：销毁订阅者

---

### 五、关闭 ROS 2 相关函数
### 1. rclpy.shutdown()
- 作用：关闭 ROS 2 系统，释放所有资源
- 程序最后必须执行

---

### 六、完整标准流程代码（带详细注释）
```python
# 导入ROS2核心库
import rclpy
# 导入节点基类
from rclpy.node import Node

# 自定义节点类
class MyNode(Node):
    def __init__(self):
        # 2. 创建节点：初始化节点，设置节点名
        super().__init__("my_standard_node")
        
        # 日志打印
        self.get_logger().info("节点已创建")

# 主函数
def main(args=None):
    # 1. 初始化：启动ROS2环境
    rclpy.init(args=args)
    
    # 2. 创建节点：实例化自定义节点
    node = MyNode()
    
    # 3. 循环运行：让节点持续处理回调
    rclpy.spin(node)
    
    # 4. 销毁节点：释放节点资源
    node.destroy_node()
    
    # 5. 关闭：关闭ROS2系统
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

---

### 七、五步流程对应函数速记表
1. **初始化**：`rclpy.init()`
2. **创建节点**：`Node.__init__()`、`super().__init__()`
3. **循环运行**：`rclpy.spin()`、`rclpy.spin_once()`
4. **销毁节点**：`node.destroy_node()`
5. **关闭**：`rclpy.shutdown()`

## 参数声明相关函数
### 一、参数声明相关函数（第一步：declare）
### 1. self.declare_parameter()
- 作用：**声明一个参数**，必须最先执行
- 语法：
```python
self.declare_parameter(参数名, 默认值)
```
- 示例：
```python
self.declare_parameter("age", 18)
self.declare_parameter("name", "ros2")
self.declare_parameter("speed", 0.5)
```

### 2. self.declare_parameters()
- 作用：**批量声明多个参数**
- 语法：
```python
self.declare_parameters(
    [],
    [
        ("param1", 10),
        ("param2", "test"),
        ("param3", True),
    ]
)
```

### 3. self.has_parameter()
- 作用：判断参数是否已声明
```python
self.has_parameter("age")
```

### 4. self.undeclare_parameter()
- 作用：取消声明参数
```python
self.undeclare_parameter("age")
```

---

### 二、参数获取相关函数（第二步：get）
### 1. self.get_parameter()
- 作用：获取单个参数对象，再取 `.value`
```python
param = self.get_parameter("age")
age = param.value
```

### 2. self.get_parameter_value()
- 作用：直接获取参数值（更简洁）
```python
age = self.get_parameter_value("age")
```

### 3. self.get_parameters()
- 作用：批量获取多个参数
```python
params = self.get_parameters(["age", "name", "height"])
```

### 4. self.get_parameters_by_prefix()
- 作用：按前缀批量获取参数
```python
params = self.get_parameters_by_prefix("camera")
```

---

### 三、参数设置/修改相关函数（第三步：set）
### 1. self.set_parameters()
- 作用：**设置/修改一个或多个参数**（最常用）
```python
from rclpy.parameter import Parameter

self.set_parameters([
    Parameter("age", Parameter.Type.INTEGER, 20),
    Parameter("name", Parameter.Type.STRING, "new_name"),
])
```

### 2. self.set_parameters_atomically()
- 作用：原子性批量设置（要么全成功，要么全失败）
```python
self.set_parameters_atomically([...])
```

---

### 四、参数工具函数（辅助）
### 1. self.list_parameters()
- 列出当前节点所有参数
```python
self.list_parameters(prefix="", depth=0)
```

### 2. self.describe_parameter()
- 获取参数描述信息
```python
self.describe_parameter("age")
```

### 3. self.describe_parameters()
- 批量获取参数描述
```python
self.describe_parameters(["age", "name"])
```

---

### 五、核心流程总结（先声明 → 再获取 → 最后设置）
### 1. 核心口诀
**先声明 declare → 再获取 get → 最后设置 set**

### 2. 最简完整示例
```python
# 1. 声明
self.declare_parameter("age", 18)

# 2. 获取
age = self.get_parameter("age").value

# 3. 设置
self.set_parameters([
    Parameter("age", Parameter.Type.INTEGER, 20)
])
```

### 3. 核心函数对应关系
- 声明：`declare_parameter()`
- 获取：`get_parameter()` / `get_parameter_value()`
- 设置：`set_parameters()`

### 4. 重要规则
- 不声明直接获取 → 报错
- 不声明直接设置 → 报错
- 参数类型必须一致（int / string / bool / float / list）










