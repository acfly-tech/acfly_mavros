# ACFly MAVROS for ROS 2 Humble

在 ROS 2 Humble 中使用新版和旧版 ACFly 飞控。`mavlink-gbp-release` 提供 MAVLink 消息定义和生成工具，`mavros-release` 提供 MAVROS、方言选择和启动配置。`humble` 分支固定两个子模块的配套提交。

## 获取源码并编译

在已安装 ROS 2 Humble 的 Ubuntu 22.04 上，从工作空间根目录执行以下命令。首次使用 `rosdep` 时先完成初始化。

```bash
mkdir -p src
git clone --branch humble --recurse-submodules https://github.com/acfly-tech/acfly_mavros.git src/acfly_mavros

source /opt/ros/humble/setup.bash
rosdep update
rosdep install --from-paths src/acfly_mavros --ignore-src --rosdistro humble -y
sudo bash src/acfly_mavros/mavros-release/mavros/scripts/install_geographiclib_datasets.sh

MAKEFLAGS=-j8 CMAKE_BUILD_PARALLEL_LEVEL=8 colcon build \
  --base-paths src/acfly_mavros --executor sequential
source install/setup.bash
```

如果已有克隆，切换到 `humble` 后可用 `git submodule update --init --recursive` 检出当前提交记录的子模块版本。构建命令只扫描 `src/acfly_mavros`，因此工作空间里的旧版源码可以保留在原处。

## 启动 ACFly 飞控

先复制默认配置，再按实际设备修改 `fcu_url` 中的串口和波特率。默认值是 `serial:///dev/ttyACM0:9600`。

```bash
cp "$(ros2 pkg prefix --share mavros)/launch/acfly_config.yaml" ./acfly_config.yaml
```

新版固件使用 `acfly` 方言。

```bash
ros2 launch mavros acfly.launch.py config:="$PWD/acfly_config.yaml"
```

旧版固件使用同一份连接配置，启动文件会选择 `acfly_legacy` 方言。

```bash
ros2 launch mavros acfly_legacy.launch.py config:="$PWD/acfly_config.yaml"
```

## 方言选择与多机部署

`mavros_node` 的 `fcu_dialect` 启动参数支持 `auto`、`acfly`、`acfly_legacy`、`px4` 和 `apm`。省略该参数时默认为 `auto`。上述两个 ACFly 启动文件分别固定对应方言。`px4.launch` 和 `apm.launch` 默认使用自动识别，也可通过 `fcu_dialect` 启动参数手动指定。

每台飞控单独启动一个 `mavros_node` 进程，并分配独立的 ROS 命名空间和飞控连接。使用 ACFly 启动文件时，用 `namespace:=uav1/mavros` 等参数区分各进程，并给每台飞控传入对应的配置文件。如果配置了 GCS 或 UDP 本地监听端口，也要为各进程分配不同端口。
