# PX4 + ROS + Gazebo 无人机仿真环境搭建指南

---

## 1. 环境概述

| 组件 | 说明 |
|------|------|
| **Gazebo** | 3D 机器人仿真平台，提供物理引擎和传感器模拟 |
| **PX4** | 开源飞控固件，支持多旋翼、固定翼等多种机型 |
| **ROS (Robot Operating System)** | 机器人中间件，负责节点间通信 |
| **MAVROS** | ROS 与 MAVLink 协议之间的桥梁 |

---

## 2. 系统要求

- **操作系统**：Ubuntu 20.04 / 22.04（推荐）
- **内存**：8 GB 以上
- **磁盘**：20 GB 以上空闲空间
- **显卡**：支持 OpenGL 3.3 以上

---

## 3. 安装步骤

### 3.1 安装 ROS

**ROS Noetic（Ubuntu 20.04）：**

```bash
# 添加软件源
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update

# 安装桌面完整版
sudo apt install ros-noetic-desktop-full

# 初始化 rosdep
sudo rosdep init
rosdep update

# 环境变量
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc

# 安装依赖工具
sudo apt install python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
```

### 3.2 安装 Gazebo

```bash
# 配置 Gazebo 软件源
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -sc) main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget -qO- https://packages.osrfoundation.org/gazebo.key | sudo apt-key add -
sudo apt update

# 安装 Gazebo
sudo apt install gazebo11 libgazebo11-dev

# 安装 ROS-Gazebo 桥接包
sudo apt install ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control
```

### 3.3 安装 PX4 固件

```bash
# 克隆 PX4 源码
cd ~
git clone https://github.com/PX4/PX4-Autopilot.git --recursive

# 运行安装脚本
cd PX4-Autopilot
bash ./Tools/setup/ubuntu.sh

# 安装 MAVROS
sudo apt install ros-noetic-mavros ros-noetic-mavros-extras
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh
sudo bash ./install_geographiclib_datasets.sh
```

---

## 4. 启动 Gazebo 无人机仿真

### 4.1 启动 PX4 SITL 仿真

```bash
cd ~/PX4-Autopilot

# 启动四旋翼 + Gazebo 仿真
make px4_sitl gazebo
```

首次启动会自动下载相关模型，耐心等待。

### 4.2 启动 MAVROS 通信

新开一个终端：

```bash
# 启动 MAVROS 节点
roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"
```

### 4.3 验证通信

```bash
# 查看 MAVROS 话题列表
rostopic list

# 查看飞控状态
rostopic echo /mavros/state
```

### 4.4 常用另起仿真的方式

| 场景 | 命令 |
|------|------|
| 默认四旋翼 | `make px4_sitl gazebo` |
| 带光学吊舱的无人机 | `make px4_sitl gazebo_typhoon_h480` |
| 固定翼 | `make px4_sitl gazebo_plane` |
| 自定义世界 | `make px4_sitl gazebo___<世界名>` |

---

## 5. 常用操作

### 5.1 基础飞行控制（通过 ROS 话题）

```bash
# 解锁飞控
rosservice call /mavros/cmd/arming "value: true"

# 切换为 Offboard 模式
rosservice call /mavros/set_mode "custom_mode: 'OFFBOARD'"

# 起飞到 2 米高度
rostopic pub /mavros/setpoint_position/local std_msgs/PoseStamped "{
  pose: {
    position: {x: 0.0, y: 0.0, z: 2.0},
    orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
  }
}" -r 20
```

### 5.2 查看仿真数据

```bash
# 查看 GPS 数据
rostopic echo /mavros/global_position/global

# 查看 IMU 数据
rostopic echo /mavros/imu/data

# 查看电池状态
rostopic echo /mavros/battery

# 可视化传感器数据
rqt_plot /mavros/imu/data
```

### 5.3 Gazebo 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + R` | 切换视角（自由/跟随） |
| `Shift + 鼠标左键` | 旋转视角 |
| `Ctrl + 鼠标左键` | 平移视角 |
| `滚轮` | 缩放 |

---

## 6. 自定义开发流程

1. **修改飞控代码** → `~/PX4-Autopilot/src/modules/` 或 `~/PX4-Autopilot/src/lib/`
2. **修改仿真模型** → `~/PX4-Autopilot/Tools/sitl_gazebo/models/`
3. **重新编译** → `make px4_sitl gazebo`
4. **编写 ROS 控制节点** → 在 ROS workspace 中开发，订阅/发布 MAVROS 话题

---

## 7. 常见问题

| 问题 | 解决方法 |
|------|----------|
| Gazebo 闪退 | 检查显卡驱动，或尝试 `export SVGA_VGPU10=0` |
| `make px4_sitl gazebo` 报错 | 确认子模块已更新：`git submodule update --init --recursive` |
| MAVROS 连接不上 | 确认 UDP 端口号一致，检查防火墙 |
| 模型加载失败 | 运行 `source ~/PX4-Autopilot/Tools/setup_gazebo.bash` |
| 内存不足 | 关闭非必要程序，或减小仿真世界复杂度 |

---

## 8. 扩展方向

- **多机编队**：同时启动多个 SITL 实例，不同端口
- **视觉避障**：添加深度相机模型，接入视觉算法
- **路径规划**：结合 ROS move_base 或自定义规划器
- **硬件在环 (HITL)**：连接真实飞控板做半实物仿真

---

> 更详细文档参见：
> - PX4 官方：[https://docs.px4.io](https://docs.px4.io)
> - MAVROS：[https://github.com/mavlink/mavros](https://github.com/mavlink/mavros)
