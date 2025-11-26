# FAST-LIVO2 ROS2 HUMBLE

## FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odometry

Thanks to hku mars lab chunran zheng for the open source excellent work

## 1. 依赖安装

### 1.1 Ubuntu 和 ROS2

- Ubuntu 22.04
- ROS2 Humble

### 1.2 系统依赖

```bash
# 安装 Sophus 库（推荐使用 ROS2 官方包）
sudo apt install ros-$ROS_DISTRO-sophus

# 安装其他依赖
sudo apt update && sudo apt install ros-humble-image-transport-plugins
```

### 1.3 PCL、Eigen 和 OpenCV

- PCL >= 1.8
- Eigen >= 3.3.4
- OpenCV >= 4.2

这些库通常已包含在 ROS2 系统中，如需单独安装请参考官方文档。

### 1.4 Livox SDK2 和驱动（可选，如果使用 Livox 雷达）

如果需要使用 Livox 雷达，请安装 Livox SDK2 和 livox_ros_driver2：

```bash
# 编译安装 Livox-SDK2
git clone https://github.com/Livox-SDK/Livox-SDK2.git
cd Livox-SDK2
mkdir build && cd build
cmake .. && make -j
sudo make install
#如果出现报错就是gcc版本太高，降低版本

# 安装 livox_ros_driver2
cd ~/your_workspace/src
git clone https://github.com/Livox-SDK/livox_ros_driver2.git
cd livox_ros_driver2
source /opt/ros/humble/setup.sh
./build.sh humble
# 有可能需要pip install lark
```


## 2. 编译

```bash
# 进入工作空间
cd ~/your_workspace

# 编译（排除 livox_ros_driver2，如果不需要或已单独编译）
colcon build --symlink-install --packages-ignore livox_ros_driver2

# 或者编译所有包
colcon build --symlink-install

# 设置环境
source install/setup.bash
```

## 3. 运行

```bash
# 确保已 source 工作空间
source install/setup.bash

# 启动节点
ros2 launch fast-livo2 mapping_mid360_realsense2.launch.py
```

## 4. 许可证

The source code of this package is released under the [**GPLv2**](http://www.gnu.org/licenses/) license.

