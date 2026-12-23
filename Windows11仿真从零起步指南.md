# Windows 11 课程仿真从零起步指南

> 面向对象：Windows 11 笔记本/台式机，课程仿真完全从零开始。  
> 目标：先在一台 Windows 电脑上完成本学期课程用到的仿真、SLAM、定位、Nav2 导航与 LLM 干跑环境；之后有实车时，再把 ROS 2 端迁到树莓派。  
> 推荐路径：**Windows 11 + WSL2 + Ubuntu 24.04 LTS + ROS 2 Jazzy + Embodied-SimLite**。

---

## 0. 先弄清楚三件事

### 0.1 这门课用的仿真平台不是 Gazebo

课件里本学期使用的仿真平台是 **Embodied-SimLite**。它是一个纯 Python 后端仿真：

- 后端负责差速运动学、激光雷达、碰撞检测和真值；
- Three.js 前端只负责渲染；
- 后端是唯一真值来源；
- 断连时会显示 `OFFLINE`，不会继续假装车在动。

所以不要一上来安装巨大的 Gazebo。除非老师另外说明，本课仿真路线以课件中的 `embodied-sim-lite` 为准。

### 0.2 为什么 Windows 上要用 WSL2

课程课件里的很多命令是 Linux 命令，例如 `apt`、`udev`、`/dev/ttyACM0`、`source /opt/ros/.../setup.bash`。为了最大程度贴合课程要求，Windows 11 上推荐用 **WSL2 安装 Ubuntu 24.04**，让 Windows 电脑扮演一个 Linux 环境。

这样的好处：

- 命令和树莓派/Ubuntu 24.04 环境最接近；
- ROS 2 安装最简单；
- WSL2 里启动的网页服务可以在 Windows 浏览器里访问；
- 后面连接树莓派时，可以只替换通信地址，不需要重学命令。

### 0.3 软件版本建议

| 组件 | 推荐版本 | 说明 |
|---|---|---|
| Windows 11 | 22H2 或更新 | 太旧的系统建议先更新 |
| WSL | WSL2 | 用来运行 Ubuntu |
| Ubuntu | 24.04 LTS | 与树莓派 5 常用课程环境一致 |
| ROS 2 | Jazzy | Ubuntu 24.04 对应版本 |
| Python | Ubuntu 自带 Python 3 | 不建议单独替换系统 Python |
| 仿真平台 | `embodied-sim-lite`，分支 `paper-sync-v1.1` | 课件指定的预习平台分支 |

建议电脑至少有：

- 16 GB 内存，8 GB 可能勉强但容易卡；
- 20 GB 以上剩余硬盘空间；
- 支持虚拟化的 CPU；
- 能访问 Gitee、ROS 软件源、PyPI 或其镜像的网络。

---

## 1. 安装 Windows 侧基础工具

### 1.1 打开管理员 PowerShell

1. 按 `Win` 键。
2. 输入 `PowerShell`。
3. 右键 **Windows PowerShell** 或 **终端**，选择 **以管理员身份运行**。

后面所有“在 Windows PowerShell 执行”的命令，都在这个窗口里运行。

### 1.2 确认 Windows 版本

在 PowerShell 里执行：

```powershell
winver
```

确认 Windows 11 版本没有太旧。如果系统提示需要更新，建议先完成 Windows 更新。

### 1.3 安装 Windows Terminal

Windows 11 通常已经内置“终端”。如果没有，执行：

```powershell
winget install --id Microsoft.WindowsTerminal -e
```

说明：Windows Terminal 可以同时开多个 Ubuntu/ROS 终端，后面会经常用到。

### 1.4 安装 Visual Studio Code，可选但推荐

```powershell
winget install --id Microsoft.VisualStudioCode -e
```

用途：

- 查看仿真代码；
- 修改 YAML 参数；
- 查看 CSV 日志；
- 直接编辑 WSL 里的文件。

VS Code 不是必需项，但后面调参数会方便很多。

---

## 2. 安装 WSL2 和 Ubuntu 24.04

### 2.1 检查是否已启用 WSL

在管理员 PowerShell 执行：

```powershell
wsl --status
```

如果提示未安装，直接继续下一步。

### 2.2 安装 Ubuntu 24.04

在管理员 PowerShell 执行：

```powershell
wsl --install -d Ubuntu-24.04
```

如果系统提示需要重启，就先重启。

重启后 Ubuntu 会继续安装，然后要求你创建：

- Ubuntu 用户名；
- Ubuntu 密码。

注意：

- 这个用户名建议用英文小写，例如 `carlab`；
- 这个密码只在 WSL/Ubuntu 里使用，输入时屏幕不会显示，这是正常现象；
- 不要使用中文用户名，避免路径问题。

### 2.3 更新 WSL

Ubuntu 安装完成后，回到 Windows PowerShell 执行：

```powershell
wsl --update
wsl --shutdown
```

然后重新打开 Ubuntu。

### 2.4 确认 WSL2

在 Windows PowerShell 执行：

```powershell
wsl -l -v
```

期望看到类似：

```text
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

`VERSION` 必须是 `2`。

### 2.5 进入 Ubuntu 的两种方式

方式一：Windows Terminal 中点击标签页下拉箭头，选择 `Ubuntu-24.04`。

方式二：PowerShell 输入：

```powershell
wsl -d Ubuntu-24.04
```

进入后命令提示符类似：

```text
carlab@DESKTOP-XXXX:~$
```

从这里开始，除非特别说明，命令都在 Ubuntu/WSL2 里执行。

---

## 3. 初始化 Ubuntu 环境

### 3.1 更新系统软件包

进入 Ubuntu 后执行：

```bash
sudo apt update
sudo apt -y upgrade
```

如果提示是否继续，按 `Y` 回车。

### 3.2 安装基础工具

```bash
sudo apt install -y git curl wget unzip \
  build-essential \
  python3-pip python3-venv \
  python3-colcon-common-extensions \
  python3-rosdep
```

说明：

- `git` 用于拉取课件仿真平台；
- `python3-venv` 用于创建 Python 虚拟环境；
- `colcon` 是 ROS 2 的构建工具；
- `rosdep` 用于补齐 ROS 包依赖。

### 3.3 初始化 rosdep

执行：

```bash
sudo rosdep init
rosdep update
```

如果提示 `rosdep` 已经初始化过，执行：

```bash
sudo rm -f /etc/ros/rosdep/sources-list.d/20-default.list
sudo rosdep init
rosdep update
```

如果因为网络原因 `rosdep update` 失败，先继续后面的安装；通常不是第一轮仿真的阻塞项。

---

## 4. 安装 ROS 2 Jazzy

### 4.1 添加 ROS 2 软件源

在 Ubuntu 里执行：

```bash
sudo apt install -y software-properties-common curl
sudo add-apt-repository universe

sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
  | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update
```

### 4.2 安装 ROS 2 Desktop 和课程需要的包

```bash
sudo apt install -y \
  ros-jazzy-desktop \
  ros-jazzy-slam-toolbox \
  ros-jazzy-navigation2 \
  ros-jazzy-nav2-bringup \
  ros-jazzy-teleop-twist-keyboard \
  ros-jazzy-tf2-tools \
  ros-jazzy-rmw-cyclonedds-cpp
```

安装时间可能较长。

说明：

- `ros-jazzy-desktop` 包含 RViz2；
- `slam-toolbox` 用于建图；
- `navigation2` 和 `nav2-bringup` 用于导航；
- `teleop-twist-keyboard` 用于键盘遥控；
- `tf2-tools` 用于查看 TF 坐标树；
- `rmw-cyclonedds-cpp` 是推荐的 DDS 中间件。

### 4.3 设置每次自动加载 ROS 2 环境

执行：

```bash
echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
echo 'export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> ~/.bashrc
echo 'export ROS_DOMAIN_ID=42' >> ~/.bashrc
source ~/.bashrc
```

`ROS_DOMAIN_ID` 可以理解为 ROS 的“频道号”：

- 全组统一；
- 不同小组避免串台；
- 学校老师如果有指定值，以老师指定为准。

### 4.4 验证 ROS 2

执行：

```bash
printenv ROS_DISTRO
printenv ROS_VERSION
ros2 --help
```

期望：

```text
jazzy
2
```

再开一个 Ubuntu 终端，执行：

```bash
ros2 topic list
```

如果输出为空或只有 `/parameter_events`、`/rosout`，说明环境干净。

---

## 5. 安装课程仿真平台 Embodied-SimLite

### 5.1 建立课程目录

```bash
mkdir -p ~/course
cd ~/course
```

### 5.2 克隆课件指定的仿真平台

课件第 2 页到第 10 页给出的平台分支是 `paper-sync-v1.1`。

执行：

```bash
git clone -b paper-sync-v1.1 \
  https://gitee.com/yfeng620/embodied-sim-lite.git

cd embodied-sim-lite
```

如果老师提供了镜像仓库或压缩包，优先用老师的版本，因为里面可能包含课堂配套参数和数据。

### 5.3 创建 Python 虚拟环境

在仿真平台目录执行：

```bash
python3 -m venv .venv --system-site-packages
source .venv/bin/activate
```

加 `--system-site-packages` 的原因：仿真代码后面可能需要和 ROS 2 的 `rclpy` 同时使用，隔离过严容易导致 ROS 2 包找不到。

激活成功后，命令提示符前面会出现：

```text
(.venv)
```

### 5.4 安装仿真平台依赖

```bash
python -m pip install --upgrade pip -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

如果清华镜像失败，可以改回：

```bash
pip install -r requirements.txt
```

### 5.5 检查仓库文件

执行：

```bash
ls
```

至少应看到课件中提到的这些脚本：

```text
inference_server.py
make_gt_map.py
nav_gateway.py
ros_bridge.py
truth_probe.py
traj_logger.py
audit/
config/
```

如果文件名略有不同，以老师当堂分发的最新仓库为准。

---

## 6. 第一次启动：最小仿真自检

### 6.1 只启动默认仿真入口

在仿真平台目录执行：

```bash
source .venv/bin/activate
python inference_server.py
```

保持这个终端不要关闭。

### 6.2 在 Windows 浏览器打开页面

打开：

```text
http://localhost:8000
```

如果看到仿真前端页面，说明：

- WSL2 网络转发正常；
- Python 依赖安装成功；
- Windows 浏览器能访问 WSL2 里的服务。

### 6.3 运行课件自检

另开一个 Ubuntu 终端：

```bash
cd ~/course/embodied-sim-lite
source .venv/bin/activate
python audit/run_action1.py
```

课件第 10 页说它包含三门自检：

1. 注入假仪表时应判红；
2. 健康系统应全绿；
3. 评测应出图。

如果这里失败，先把截图和终端输出保存，不要直接开始后面的 SLAM。

### 6.4 关闭默认仿真入口

回到运行 `python inference_server.py` 的终端，按：

```text
Ctrl + C
```

重要：后面做 SLAM、定位、导航时，必须使用静态世界模式的 `nav_gateway.py`，不要和默认入口 `inference_server.py` 同时运行。课件反复强调：**静态世界模式专用，静态世界模式与默认入口不得同时运行。**

---

## 7. 标准仿真启动结构

从这一节开始，建议使用 Windows Terminal 开多个 Ubuntu 标签页，每个终端职责固定。

| 终端 | 作用 |
|---|---|
| 终端 1 | 生成真值图并启动静态世界网关 |
| 终端 2 | 启动 ROS 2 桥接 |
| 终端 3 | 检查 ROS 2 话题、频率和 TF |
| 终端 4 | 启动 SLAM / AMCL / Nav2 |
| 终端 5 | 遥控或记录日志 |
| 终端 6 | RViz2 |

### 7.1 终端 1：生成真值图并启动静态世界

```bash
cd ~/course/embodied-sim-lite
source .venv/bin/activate

python make_gt_map.py --seed G01 --out .
python nav_gateway.py --seed G01 --slip 0
```

说明：

- `G01` 换成你们组号或老师指定的种子；
- `make_gt_map.py` 会生成真值地图 `map_gt.pgm` 和 `map_gt.yaml`；
- `--slip 0` 表示里程计无漂移，适合第一轮调试；
- 后面做仿真–实车对照时，按课件要求把 `--slip` 换成你们组的值。

保持 `nav_gateway.py` 运行。

### 7.2 终端 2：启动 ROS 2 桥接

```bash
cd ~/course/embodied-sim-lite
source ~/.bashrc
source .venv/bin/activate

SIM_GATEWAY_WS=ws://localhost:8000/ws python ros_bridge.py
```

说明：

- 如果仿真后端和 ROS 2 桥接都在同一台 WSL2 里，地址就是 `ws://localhost:8000/ws`；
- 如果以后仿真后端在 Windows 或另一台电脑上，要改成对应电脑 IP；
- 桥接成功后，才会出现 `/odom`、`/scan` 和 TF。

### 7.3 终端 3：检查话题

```bash
source ~/.bashrc

ros2 topic list
ros2 topic hz /odom
ros2 topic hz /scan
ros2 topic echo /odom --once
```

课件约定仿真桥接后的 `/odom` 约为 10 Hz。`/scan` 也应稳定发布。

再看 TF：

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

如果没有 `base_link`，尝试按课件平台约定查看：

```bash
ros2 run tf2_ros tf2_echo odom base_footprint
```

课件第 3 课写明：孪生侧 TF 通常是 `odom → base_footprint → {base_link, laser_frame}`。

---

## 8. 启动 SLAM 建图

### 8.1 准备输出目录

```bash
cd ~/course/embodied-sim-lite
mkdir -p maps logs data
```

### 8.2 启动 slam_toolbox

课件第 3 课给出的命令是：

```bash
ros2 launch slam_toolbox online_async_launch.py \
  slam_params_file:=config/mapper_real.yaml
```

如果仓库里没有 `config/mapper_real.yaml`，使用老师分发的 S2 参数导出包；不要凭空编造物理参数。

### 8.3 打开 RViz2

另开终端：

```bash
source ~/.bashrc
rviz2
```

RViz2 推荐配置：

1. 把 **Fixed Frame** 设为 `map` 或 `odom`；
2. 添加 **LaserScan**，话题选 `/scan`；
3. 在 LaserScan 显示项里把 **Reliability Policy** 改为 **Best Effort**；
4. 添加 **TF**；
5. 添加 **Map**，订阅 `/map`。

课件特别提醒：RViz2 订阅 `/scan` 时必须设 **QoS = Best Effort**，否则经常收不到点云。这是本平台最高频问题之一。

### 8.4 启动键盘遥控

另开终端：

```bash
source ~/.bashrc
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

操作建议：

- 保持终端获得键盘焦点；
- 先原地缓慢转向；
- 再小段前进；
- 绕行两圈；
- 不要追求速度，SLAM 需要前后帧有足够重叠。

课件要求：

1. 建图要慢；
2. 绕两圈，给回环闭合机会；
3. 存图前检查走廊是否接上、起点附近墙体是否对齐。

### 8.5 保存地图

确认地图基本闭合后，另开终端：

```bash
cd ~/course/embodied-sim-lite
mkdir -p maps
ros2 run nav2_map_server map_saver_cli -f maps/sim_G01
```

把 `G01` 换成你们组号。

保存后检查：

```bash
ls -lh maps/
```

必须同时有：

```text
maps/sim_G01.pgm
maps/sim_G01.yaml
```

缺 `.pgm` 或 `.yaml` 都按不完整交付处理。

### 8.6 与真值图对照

真值图在当前目录：

```text
map_gt.pgm
map_gt.yaml
```

在 Windows 里也可以直接访问 WSL 文件：

```text
\\wsl$\Ubuntu-24.04\home\<你的Ubuntu用户名>\course\embodied-sim-lite\
```

对照检查：

| 检查项 | 含义 |
|---|---|
| 重影 | 同一面墙出现两条平行线 |
| 缺口 | 真值图里有墙，建图里没有 |
| 畸变 | 直角不直、长走廊弯曲、虚假结构 |

课件要求把这三项记录下来，并指出具体图上位置。

---

## 9. 重定位与定位可信度实验

### 9.1 停止 SLAM 建图

先停止：

- `slam_toolbox` 终端，按 `Ctrl + C`；
- `teleop_twist_keyboard` 终端，按 `Ctrl + C`。

保持继续运行：

- `nav_gateway.py`;
- `ros_bridge.py`。

### 9.2 启动 AMCL 定位栈

```bash
cd ~/course/embodied-sim-lite
source ~/.bashrc

ros2 launch nav2_bringup localization_launch.py \
  map:=maps/sim_G01.yaml
```

### 9.3 在 RViz2 给初始位姿

打开或回到 RViz2：

1. 添加 **Map**，订阅 `/map`；
2. 添加 **LaserScan**，订阅 `/scan`，QoS 改为 **Best Effort**；
3. 添加 **PoseArray**，订阅 `/particle_cloud`；
4. 添加 **TF**；
5. 使用顶部工具 **2D Pose Estimate**，在地图上点选车头实际位置和朝向。

观察粒子云是否收敛。

### 9.4 读取 AMCL 估计

在标记点停止后，另开终端：

```bash
ros2 topic echo /amcl_pose --once
```

记录：

- 估计 `x`；
- 估计 `y`；
- 估计朝向 `θ`；
- 协方差椭圆大小；
- 收敛、发散或锁定。

### 9.5 读取真值

另开终端：

```bash
cd ~/course/embodied-sim-lite
source .venv/bin/activate
python truth_probe.py --host localhost
```

如果脚本参数不同，先执行：

```bash
python truth_probe.py --help
```

再按仓库实际用法运行。

课件要求：**先记录 AMCL 估计，再读真值**。两条证据链必须独立，不能互相参照后修改数据。

### 9.6 完成 5 个点 × 2 种条件

| 条件 | 操作 |
|---|---|
| 条件 A | 给正确初始位姿 |
| 条件 B | 给位置偏置约 1 m、朝向也有偏差的初始位姿 |

每个点都要记录四项：

1. AMCL 估计；
2. 真值；
3. 误差；
4. 协方差椭圆目视大小。

课件要求至少 1 个点放在你们预判的不可信区域。

---

## 10. Nav2 自主导航

### 10.1 停止定位栈

如果刚做完 AMCL 实验，先按 `Ctrl + C` 停止 `localization_launch.py`。

保持运行：

- `nav_gateway.py`;
- `ros_bridge.py`。

### 10.2 生成导航参数

课件第 4 课命令：

```bash
cd ~/course/embodied-sim-lite
source .venv/bin/activate
python make_nav2_params_navmode.py --out nav2_params_sim.yaml
```

生成后必须人工核对：

| 参数 | 检查内容 |
|---|---|
| 控制器 | 是否使用 RPP |
| 倒车 | 是否禁倒车 |
| footprint | 是否为本组车的实际轮廓，不能沿用示例值 |
| `inflation_radius` | 是否从 0.30 m 起步，并根据最窄通道小步调整 |
| 最大速度 | 是否与课件建议和实车参数一致 |

### 10.3 启动真值定位导航栈

课件第 4 课命令：

```bash
bash nav_stack_truthloc.sh map_gt.yaml nav2_params_sim.yaml
```

这个栈用于：

- 导航稳定演示；
- 软件化失效注入；
- 真值日志记录。

课件说明：真值定位栈中 `map → odom` 是恒等变换。

### 10.4 启动轨迹日志

另开终端：

```bash
cd ~/course/embodied-sim-lite
source .venv/bin/activate
mkdir -p logs
python traj_logger.py --out logs/traj_G01_run1.csv
```

每次导航建议单独一份日志，例如：

```text
logs/traj_G01_run1.csv
logs/traj_G01_run2.csv
logs/traj_G01_run3.csv
```

### 10.5 发导航目标

打开 RViz2：

1. 添加 **Map**；
2. 添加 **Path**；
3. 添加 **LaserScan**，QoS 设为 **Best Effort**；
4. 添加 **TF**；
5. 使用 **2D Goal Pose** 或 **Nav2 Goal** 下发目标。

按课件要求：

1. 单点导航至少三次；
2. 其中一个目标要贴近不可信区域边缘；
3. 多点巡航一圈；
4. 同一路线至少连跑两遍。

验收口径不是“跑过一次就行”，而是：

```text
连跑两遍行为一致。
```

### 10.6 观察结果

每次导航记录：

| 项目 | 说明 |
|---|---|
| 是否到达 | Goal succeeded |
| 终点误差 | 与目标点的距离 |
| 用时 | 秒表或日志时间 |
| 路径形态 | 是否绕远、抖动、擦墙 |
| 恢复行为 | 触发到第几级，第几级救回来 |
| 最终结果 | SUCCEEDED / FAILED / TIMEOUT |
| 原因 | 必须是可读文字，不是错误码 |

课件特别强调：

- 超时必须先取消导航，再返回 `TIMEOUT`；
- 不返回比失败更恶劣；
- 失败必须带原因。

---

## 11. 四类失效注入

课件第 4 课的执行优先级是：

```text
① 动态障碍 → ④ 不可达目标 → ② 感知降级 → ③ 定位先验扰动
```

纪律：

- 一次只注入一个异常；
- 注入前先回到基线；
- 全程录屏；
- 每类记录四要素：现象、根因、系统行为、能力边界。

### 11.1 动态障碍注入

课件命令：

```bash
python scan_inject.py --bearing 0 --dist 1.5 --width 0.4
```

操作要点：

1. 先记录无异常导航基线；
2. 注入虚拟障碍；
3. 按课件要求把 Nav2 使用的 scan 话题重映射为 `/scan_injected`；
4. 重启 Nav2；
5. 观察是局部绕行、全局重规划，还是触发恢复行为。

记录时不要写“它自己恢复了”，要写动作级行为，例如：

```text
先清除局部代价地图，无效；后退 0.3 m；第二次重试后成功。
```

### 11.2 不可达目标

从真值图的障碍表里选一个位于障碍物内部的目标点，在 RViz2 下发目标。

记录系统是：

- 快速返回 `FAILED`；
- 带上“目标位于障碍物内”这类可读原因；
- 还是长时间重规划、不返回。

这是课程里非常重要的审计点：**有依据的失败反馈优于伪装执行。**

### 11.3 感知降级

课件命令：

```bash
python scan_mask.py --sector 30
```

操作要点：

1. 屏蔽 30% 连续视场；
2. 按课件要求把 Nav2 的 scan 话题重映射为 `/scan_masked`；
3. 跑与基线相同的路线；
4. 观察盲区侧是否先出问题。

记录系统行为：

- 减速；
- 停止；
- 上报；
- 绕行；
- 还是照常硬闯。

### 11.4 定位先验扰动

课件说明：孪生侧这一项不是真绑架，因为仿真平台没有世界侧位姿重置接口。

操作：

1. 从真值定位栈切换到 AMCL 栈；
2. 在导航途中发布偏置约 1 m 的 `/initialpose`；
3. 在公共不可信区域附近重复一次；
4. 记录是否重新收敛、用时、是否锁定。

切换命令按课件：

```bash
ros2 launch nav2_bringup bringup_launch.py map:=map_gt.yaml
```

然后在 RViz2 中使用 **2D Pose Estimate** 发布偏置 1 m 的错误先验。

---

## 12. 后续 LLM 干跑环境

第 7 课开始需要接入大模型。可以先做 `--dry-run`，不要急着接实车。

### 12.1 准备环境变量

在 WSL 里临时设置：

```bash
export LLM_BASE_URL="https://你的大模型服务地址/v1"
export LLM_API_KEY="你的密钥"
export LLM_MODEL="你的模型名"
```

更推荐把密钥放在 `.env` 中：

```bash
cp .env.example .env 2>/dev/null || true
nano .env
```

写入：

```text
LLM_BASE_URL=https://你的大模型服务地址/v1
LLM_API_KEY=你的密钥
LLM_MODEL=你的模型名
```

然后确保 `.env` 不会被提交：

```bash
grep -q '^\.env$' .gitignore || echo '.env' >> .gitignore
```

课件三条纪律：

1. 密钥不上投影屏；
2. `.env` 不进仓库；
3. 泄露立即更换。

### 12.2 只验证变量存在，不打印内容

```bash
[ -n "$LLM_API_KEY" ] && [ -n "$LLM_BASE_URL" ] && echo "已设置"
```

不要执行：

```bash
echo "$LLM_API_KEY"
```

### 12.3 首次干跑

课件第 7 课命令：

```bash
python llm_planner.py --dry-run --temperature 0.2 "去门口"
```

期望输出形态是合法的 `tool_calls` 或文字拒绝，不能自由编造坐标。

### 12.4 随机性审计

课件命令：

```bash
for t in 0.2 0.8; do
  for i in $(seq 1 10); do
    python llm_planner.py --dry-run --temperature $t \
      "到桌子那，看看上面有什么" \
      >> "audit_common_${t}.log"
  done
done
```

记录：

1. 同一指令在 10 次里的步骤序列；
2. 一致率；
3. 变体数；
4. 最离谱样本。

纪律：指令一字不改，提示词和 schema 冻结后不能中途改。

---

## 13. 每次开机后的标准启动流程

Windows 开机后：

1. 打开 Windows Terminal；
2. 打开 Ubuntu 24.04；
3. 进入仿真仓库；
4. 激活虚拟环境；
5. 先起静态世界网关；
6. 再起 ROS 2 桥接；
7. 再起 SLAM / AMCL / Nav2；
8. 最后开 RViz2。

可以背成一句：

```text
先网关，再桥接，再栈，最后看。
```

最小命令清单：

```bash
# 终端 1
cd ~/course/embodied-sim-lite
source .venv/bin/activate
python make_gt_map.py --seed G01 --out .
python nav_gateway.py --seed G01 --slip 0

# 终端 2
cd ~/course/embodied-sim-lite
source ~/.bashrc
source .venv/bin/activate
SIM_GATEWAY_WS=ws://localhost:8000/ws python ros_bridge.py

# 终端 3
source ~/.bashrc
ros2 topic list
ros2 topic hz /odom
ros2 topic hz /scan

# 终端 4
source ~/.bashrc
ros2 launch slam_toolbox online_async_launch.py \
  slam_params_file:=config/mapper_real.yaml

# 终端 5
source ~/.bashrc
ros2 run teleop_twist_keyboard teleop_twist_keyboard

# 终端 6
source ~/.bashrc
rviz2
```

---

## 14. 正确的关闭顺序

关闭时不要直接关 Windows Terminal，建议按以下顺序：

1. 停止 RViz2；
2. 停止键盘遥控；
3. 停止 SLAM / AMCL / Nav2；
4. 停止日志记录脚本；
5. 停止 ROS 2 桥接；
6. 停止仿真网关；
7. 保存并备份数据。

每个终端都是：

```text
Ctrl + C
```

如果怀疑有残留进程：

```bash
pgrep -af "ros_bridge|nav_gateway|slam_toolbox|nav2|rviz2"
```

确认是残留后再清理：

```bash
pkill -f ros_bridge.py
pkill -f nav_gateway.py
pkill -f rviz2
```

课件特别强调：桥接只允许一个实例。重启前必须清理残留，否则会出现同名话题双源发布，导致 AMCL 发散。

---

## 15. 备份和数据管理

### 15.1 每次实验后备份

至少备份：

```text
maps/
logs/
data/
config/
nav2_params_sim.yaml
《定位误差统计表》
《失效模式记录表》
预注册单
录像
截图
```

建议建立类似目录：

```bash
mkdir -p ~/course/backup/2026-10-25_G01
cp -a maps logs data config \
  nav2_params_sim.yaml \
  ~/course/backup/2026-10-25_G01/
```

### 15.2 Git 提交建议

不要提交大视频、密钥和临时日志缓存。

```bash
git status
git add maps/sim_G01.pgm maps/sim_G01.yaml nav2_params_sim.yaml
git commit -m "G01: save first Windows simulation map and nav params"
git push
```

如果仓库没有远程分支，先按老师要求创建或使用老师提供的组仓库。

---

## 16. 常见问题排查

### 16.1 WSL 安装失败

检查 CPU 虚拟化：

```powershell
systeminfo
```

关注：

```text
虚拟化固件中已启用虚拟化: 是
```

如果 BIOS 里没有开启 VT-x/AMD-V，需要：

1. 重启进入 BIOS/UEFI；
2. 找到 Intel VT-x、AMD SVM、Virtualization Technology；
3. 开启；
4. 保存退出。

### 16.2 Ubuntu 里 `apt update` 很慢或失败

先确认网络。若学校网络限速，可以换 Ubuntu 软件源，例如阿里云或清华源。

备份源文件：

```bash
sudo cp /etc/apt/sources.list.d/ubuntu.sources \
  /etc/apt/sources.list.d/ubuntu.sources.bak
```

如果不确定如何改，不要乱改，先问老师或使用手机热点。

### 16.3 浏览器打开 `http://localhost:8000` 为空

检查服务是否真的在监听：

```bash
ss -ltnp | grep 8000
```

如果没有任何输出：

- 确认是运行 `inference_server.py` 还是 `nav_gateway.py`；
- 看终端是否报 Python 依赖错误；
- 确认在正确目录并激活了虚拟环境。

### 16.4 `ros2 topic list` 里没有 `/odom` 或 `/scan`

逐项检查：

1. `nav_gateway.py` 是否还在运行；
2. `ros_bridge.py` 是否报 WebSocket 连接失败；
3. 两个终端的 `ROS_DOMAIN_ID` 是否一致；
4. 是否有多个桥接残留；
5. `RMW_IMPLEMENTATION` 是否统一。

快速检查：

```bash
printenv ROS_DOMAIN_ID
printenv RMW_IMPLEMENTATION
pgrep -af ros_bridge.py
```

### 16.5 RViz2 收到不到 `/scan`

最高频原因是 QoS 不匹配。

处理：

1. 在 RViz2 左侧选中 `LaserScan`；
2. 找到 **Reliability Policy**；
3. 从 Reliable 改为 **Best Effort**。

### 16.6 RViz2 黑屏或图形异常

WSL 图形环境可能需要更新：

```powershell
wsl --update
wsl --shutdown
```

如果还不行，在 Ubuntu 里尝试：

```bash
export LIBGL_ALWAYS_SOFTWARE=1
rviz2
```

### 16.7 SLAM 地图重影或断裂

课件给出的原因主要是：

1. 建图太快；
2. 只绕了一圈，没有回环；
3. 噪声先验不合适；
4. 建图时环境中有动态干扰。

处理：

- 重新慢速建图；
- 绕两圈；
- 保存参数和过程数据；
- 不要在看到坏结果后偷偷改参数。

### 16.8 Nav2 目标不可达

先检查：

1. 目标是否在障碍物内；
2. 膨胀半径是否太大；
3. footprint 是否过宽；
4. 地图是否过期；
5. TF 是否完整；
6. 代价地图是否更新。

课件要求膨胀半径从 `0.30 m` 起步，然后根据实际最窄通道小步调整，每次修改都要记录理由并回归测试。

### 16.9 键盘遥控不动

检查：

1. 键盘焦点必须在 `teleop_twist_keyboard` 所在终端；
2. `ros_bridge.py` 是否在转发 `/cmd_vel`；
3. 仿真前端是否在线；
4. 是否超过平台速度限制。

### 16.10 WSL 网络和树莓派互通

以后如果要树莓派连接 Windows 电脑上的仿真服务：

1. 在 Windows PowerShell 查询本机 IP：

```powershell
ipconfig
```

2. 在树莓派上把桥接地址写成：

```bash
SIM_GATEWAY_WS=ws://<Windows电脑IP>:8000/ws python ros_bridge.py
```

3. 确认 Windows 防火墙允许 8000 端口。

注意：如果都在本机 WSL2 里跑，仍然使用 `ws://localhost:8000/ws`，不要乱改 IP。

---

## 17. 与课件验收对应的准备清单

### 第 2 课：仿真–实车基线

你需要准备：

- `embodied-sim-lite` 能启动；
- `audit/run_action1.py` 自检通过；
- 真值图可以生成；
- 理解真值位姿和含漂移里程计的区别；
- 记录仿真预测值。

对应课件交付：

- 单命令起机；
- 装配后复检回执；
- 《仿真–实车差异记录表》首页；
- 《预注册单·教学版》。

### 第 3 课：SLAM 与定位可信度

你需要准备：

- SLAM 能建图；
- `map_saver_cli` 能保存 `.pgm` 和 `.yaml`;
- AMCL 能重定位；
- RViz2 能看 `/scan`、`/map`、TF 和粒子云；
- `truth_probe.py` 能取真值。

对应课件交付：

- 地图两件套；
- 《定位误差统计表》；
- TF 树诊断报告；
- 《定位不可信区域图》；
- 参数迁移说明。

### 第 4 课：Nav2 与失效注入

你需要准备：

- Nav2 能下发目标；
- `traj_logger.py` 能记录 CSV；
- 能跑同一路线两遍；
- 能观察恢复行为；
- 能实现或理解 `navigate_to` 的三种结果。

对应课件交付：

- 孪生侧导航稳定演示；
- `navigate_to` 服务；
- 《失效模式记录表》;
- 三条能力边界声明；
- 导航日志。

### 第 6 课：语义地图

你需要准备：

- 真值定位栈能跑；
- `semantic_mapper.py` 能读 TF 和检测；
- `det_inject.py` 能注入合成检测；
- 能检查正前方目标登记点偏差。

课件验收点：

- 正前方 1 m 的目标登记点偏差应满足课程要求；
- 左侧目标登记在车头左侧；
- 右侧目标登记在车头右侧；
- 重复 `label` 能合并，`n_obs` 增加。

### 第 7 课：LLM 干跑

你需要准备：

1. 环境变量已设置；
2. schema 经过人工审计；
3. 白名单和 JSON Schema 校验器能拒绝非法输出；
4. `--dry-run` 能产生日志；
5. 能完成两档温度 × 10 次的随机性审计。

---

## 18. 重要的课程纪律

1. **先求证，再信任。**  
   系统报告成功、协方差小、频率正常，都不等于物理正确。

2. **凡物理常数必须有出处。**  
   轮距、最大速度、footprint、膨胀半径、噪声先验，不能随手使用示例值。

3. **静态世界和默认入口不要同时跑。**  
   `inference_server.py` 与 `nav_gateway.py` 不能同时运行。

4. **桥接只允许一个实例。**  
   重启前先清理 `ros_bridge.py` 残留。

5. **先写预注册判据，再采数据。**  
   阈值、种子、标记点、条件 B 偏置量都要先冻结。

6. **失败数据也要保存。**  
   翻车数据比“一切正常”的照片更有价值。

7. **改参数必须记录，并回归测试。**  
   不是改完看起来更好就算改进。

8. **密钥和配置安全。**  
   `.env` 不进仓库，密钥不上屏幕，泄露立即更换。

---

## 19. 建议的第一周时间表

### 第 1 天：装系统

目标：Windows Terminal + WSL2 + Ubuntu 24.04 可用。

```text
完成标准：能进入 Ubuntu，能 sudo apt update，能打开浏览器访问 Ubuntu 里的网页。
```

### 第 2 天：装 ROS 2

目标：ROS 2 Jazzy 安装成功。

```text
完成标准：ros2 topic list 正常；printenv ROS_DISTRO 输出 jazzy；ros2 --help 正常。
```

### 第 3 天：装仿真平台

目标：Embodied-SimLite 可运行。

```text
完成标准：浏览器能打开 http://localhost:8000；audit/run_action1.py 能跑完并保存结果。
```

### 第 4 天：跑静态世界和桥接

目标：`/odom`、`/scan`、TF 正常。

```text
完成标准：ros2 topic hz /odom 约为 10 Hz；RViz2 能看到 /scan。
```

### 第 5 天：SLAM 建图

目标：完成第一张仿真地图。

```text
完成标准：maps/sim_G01.pgm 和 maps/sim_G01.yaml 同时存在；地图基本闭合。
```

### 第 6 天：重定位

目标：AMCL 初始位姿和粒子云实验可跑。

```text
完成标准：能同时记录 AMCL 估计和 truth_probe 真值。
```

### 第 7 天：Nav2

目标：单点导航和多点巡航可演示。

```text
完成标准：三目标到达；同一路线连跑两遍行为一致；traj_logger 生成 CSV。
```

---

## 20. 一页速查

### 安装核心

```powershell
# Windows PowerShell 管理员
wsl --install -d Ubuntu-24.04
wsl --update
wsl --shutdown
```

```bash
# Ubuntu 24.04
sudo apt update
sudo apt -y upgrade
sudo apt install -y git curl wget build-essential python3-pip python3-venv \
  python3-colcon-common-extensions python3-rosdep
```

### ROS 2

```bash
echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
echo 'export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> ~/.bashrc
echo 'export ROS_DOMAIN_ID=42' >> ~/.bashrc
source ~/.bashrc
ros2 topic list
```

### 仿真平台

```bash
mkdir -p ~/course
cd ~/course
git clone -b paper-sync-v1.1 \
  https://gitee.com/yfeng620/embodied-sim-lite.git
cd embodied-sim-lite

python3 -m venv .venv --system-site-packages
source .venv/bin/activate
python -m pip install --upgrade pip -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 默认自检

```bash
python inference_server.py
```

浏览器：

```text
http://localhost:8000
```

```bash
python audit/run_action1.py
```

### 静态世界

```bash
python make_gt_map.py --seed G01 --out .
python nav_gateway.py --seed G01 --slip 0
SIM_GATEWAY_WS=ws://localhost:8000/ws python ros_bridge.py
ros2 topic hz /odom
ros2 topic hz /scan
```

### SLAM

```bash
ros2 launch slam_toolbox online_async_launch.py \
  slam_params_file:=config/mapper_real.yaml

ros2 run teleop_twist_keyboard teleop_twist_keyboard
ros2 run nav2_map_server map_saver_cli -f maps/sim_G01
```

### 定位

```bash
ros2 launch nav2_bringup localization_launch.py \
  map:=maps/sim_G01.yaml

ros2 topic echo /amcl_pose --once
python truth_probe.py --host localhost
```

### 导航

```bash
python make_nav2_params_navmode.py --out nav2_params_sim.yaml
bash nav_stack_truthloc.sh map_gt.yaml nav2_params_sim.yaml
python traj_logger.py --out logs/traj_G01_run1.csv
```

### LLM 干跑

```bash
python llm_planner.py --dry-run --temperature 0.2 "去门口"
```

---

## 21. 最后检查清单

在开始正式课程作业前，确认以下全部为“是”。

| # | 检查项 | 结果 |
|---|---|---|
| 1 | Windows 11 已更新 | ⬜ |
| 2 | WSL2 已启用 | ⬜ |
| 3 | Ubuntu 24.04 已安装并更新 | ⬜ |
| 4 | ROS 2 Jazzy 已安装 | ⬜ |
| 5 | `ROS_DISTRO` 输出 `jazzy` | ⬜ |
| 6 | `RMW_IMPLEMENTATION` 已统一 | ⬜ |
| 7 | `ROS_DOMAIN_ID` 已统一 | ⬜ |
| 8 | Embodied-SimLite 克隆成功 | ⬜ |
| 9 | Python 虚拟环境依赖安装成功 | ⬜ |
| 10 | 默认仿真页面能打开 | ⬜ |
| 11 | `audit/run_action1.py` 能运行 | ⬜ |
| 12 | 静态世界网关能启动 | ⬜ |
| 13 | ROS 2 桥接能启动 | ⬜ |
| 14 | `/odom` 和 `/scan` 可见 | ⬜ |
| 15 | `/odom` 频率约 10 Hz | ⬜ |
| 16 | RViz2 能显示 `/scan` | ⬜ |
| 17 | RViz2 LaserScan QoS 已设 Best Effort | ⬜ |
| 18 | SLAM 能建图 | ⬜ |
| 19 | 地图 `.pgm` 和 `.yaml` 同时保存 | ⬜ |
| 20 | AMCL 能重定位 | ⬜ |
| 21 | `truth_probe.py` 能取真值 | ⬜ |
| 22 | Nav2 能下发目标 | ⬜ |
| 23 | Nav2 同一路线连跑两遍一致 | ⬜ |
| 24 | `traj_logger.py` 能生成 CSV | ⬜ |
| 25 | 数据和配置已备份 | ⬜ |
| 26 | `.env` 不在 Git 追踪范围 | ⬜ |

---

## 22. 一句话总结

在 Windows 11 上做这门课的仿真，最稳的路线不是直接在 Windows 里硬跑 ROS 2，而是：

```text
Windows 11 提供 WSL2/Linux 环境；
Ubuntu 24.04 承载 ROS 2 Jazzy；
Embodied-SimLite 提供仿真真值和前端；
RViz2、slam_toolbox、AMCL、Nav2 消费这些数据；
所有结果按课件要求实测、记录、备份、归因。
```

