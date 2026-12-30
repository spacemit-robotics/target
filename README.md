# 目标配置

本目录存放 **构建目标配置文件**（`*.json`），用于 `lunch` 选择、`m` / `build.sh` 构建时指定要编译的包及其选项。

## 目录简介

- **作用**：选择启用的 CMake 包与 ROS2 包、外设驱动、并行数等，一次 `lunch` 后，`m` 与 `build.sh` 均按该配置构建。
- **格式**：JSON，需 `jq` 解析（构建系统依赖）。

## 现有目标

| 文件 | 说明 |
| ---- | ---- |
| `k1-muse-pipro-microchick.json` | K1 MUSE Pi Pro 小鸡轮腿机器人，含实机控制、标定工具和网页遥控 |
| `k3-com260-minimal.json` | K3 COM260 板卡，最小配置 |
| `k3-com260-kit-humanoid-unitree-g1.json` | 宇树 G1 实机运控、MuJoCo 仿真、VoiceKit、Intent 及 Omni Agent |
| `k3-com260-kit-humanoid-linglong.json` | 灵龙人形机器人，MuJoCo 仿真与 whole_body 实机链 |
| `k3-com260-lekiwi.json` | K3 COM260，lekiwi 产品配置 |
| `k3-com260-diablo.json` | K3 COM260，diablo 产品配置 |
| `k3-com260-unitree-go2.json` | Go2 整机。运控和外设、VoiceKit、Intent、Omni Agent、快照、人员跟随、双目定位与 PCT/SCAN 导航 |

## 如何使用

```bash
# 交互选择（source envsetup 后）
source build/envsetup.sh
lunch

# 直接指定
lunch k3-com260-minimal

# 或通过环境变量（脚本/CI）
BUILD_TARGET=k3-com260-minimal ./build/build.sh all
```

## 构建 Microchick

使用默认工作区或 `core,microchick` 组，在 SDK 根目录执行以下命令。

```bash
source build/envsetup.sh
lunch k1-muse-pipro-microchick
m
```

运行目录为 `output/rootfs`。在 K1 上用 `output/rootfs/bin/microchick-check status` 查看本机标定。首次使用先按 `application/native/microchick/docs/bringup.md` 检查接线并标定，再运行 `output/rootfs/bin/microchick serve`。模型及 Python 依赖由应用构建脚本准备，K1 系统需提供 Python 3 和 NumPy。

## 构建 G1 语音组件

用 Robotics manifest 的默认组同步工作区。仅同步人形分组的工作区还需补齐语音依赖。选择 `lunch k3-com260-kit-humanoid-unitree-g1` 后执行 `m`。VoiceKit 会按包依赖引入音频和五个语音模型组件。目标包含独立的 Intent 组件及 Omni Agent wheel，G1 包安装站点模板和启动器。构建不会修改现有站点、启用服务或授予运动控制权。双板部署仅在导航板运行 VoiceKit 和 Agent，连接运控板的操作服务。请按 G1 仓库 `integrations/omni_agent/README.md` 配置设备、模型和用户服务。

## 单独构建 Omni Agent

Omni Agent 作为通用组件提供，单独构建时无需选择板级目标。原先使用独立目标 `k3-com260-omni-agent` 的工作区请先同步最新的 manifest 和 target，然后从 SDK 根目录执行以下命令。

```bash
source build/envsetup.sh
cd components/omni_agent
mm
```

生成的 wheel 位于 SDK 根目录下的 `output/staging/share/omni-agent/wheels/`。

## 单独构建 VoiceKit

VoiceKit 同样按组件构建，无需选择板级目标。原先使用 `k3-com260-voicekit` 的工作区同步后，从 SDK 根目录执行以下命令。

```bash
source build/envsetup.sh
cd components/voice_kit
mm --with-deps
```

首次构建需要 `--with-deps`，它会先编译音频和五个语音模型组件。之后只改 VoiceKit 时用 `mm` 即可。命令行工具位于 `output/staging/bin/voicekit-cli`。

## 构建 Go2 整机

在 K3 上使用 Robotics manifest 的 `go2-agent` 组。原先使用 `k3-com260-unitree-go2-agent` 的工作区同步后改选 `k3-com260-unitree-go2`。原先只下载运控分组的工作区，先用 `-g go2-agent` 重新执行 `repo init` 并同步，否则构建会报缺少组件。

准备好系统依赖后执行以下命令。需要自动安装缺失的系统依赖时，可使用 SDK 的 `AUTO_INSTALL_DEPS=yes`。

```bash
source build/envsetup.sh
lunch k3-com260-unitree-go2
m -j2
sudo output/rootfs/bin/go2-agent install --fast-only
```

使用完整的 `m`。`middleware/ros2/slam/spacemit-vslam` 的构建脚本负责相机、定位、导航和 `mpp_msgs`，随后编译 Go2 适配器和快照节点。`m -C` 跳过 ROS 2 阶段。生成的两个 wheel 位于 `output/rootfs/share/{omni-agent,spacemit-intent}/wheels/`，VoiceKit 和整机工具位于 `output/rootfs/bin/`。

`m` 同时准备 YOLOv8n、AVTrack 和与导航共用的 LAS2。没有缓存时需联网下载权重和 Go 网关依赖。离线复用时请提前备齐依赖和模型，使用 `GO2_AGENT_OFFLINE=1` 让 Agent 校验已有资源。该选项只控制 Agent 的资源准备。

`--fast-only` 生成本地语音配置，配好双目相机与标定即可用语音开启跟随。地点导航还需地图，使用学习特征地图时另备重定位模型。详见 [Go2 Agent 使用指南](https://github.com/spacemit-robotics/unitree-go2/blob/main/docs/omni-agent.md)。

构建和安装均不启动服务。只用运控时，跳过 `go2-agent install`，按 [Go2 使用说明](https://github.com/spacemit-robotics/unitree-go2/blob/main/docs/usage.md)启动即可。不同目标请使用独立的工作区或干净的构建输出。

## JSON 字段说明

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `version` | string | 配置版本，如 `"1.0"` |
| `board` | string | 板卡标识，如 `"k3-com260"` |
| `product` | string | 产品名，如 `"minimal"`、`"lekiwi"` |
| `description` | string | 配置描述（lunch 菜单显示） |
| `enabled_packages` | string[] | 启用的包列表，路径如 `components/peripherals/motor`、`middleware/ros2/mlink/cpp` |
| `enabled_package_options` | object | 各包的选项，如外设启用的驱动 |
| `options` | object | 全局选项 |

### enabled_package_options

用于给特定包传递构建选项。外设包常用 `enabled_drivers` 指定要启用的驱动；组件也可用
自身定义的选项启用条件依赖，例如 `humanoid_common.enabled_backends`：

```json
"enabled_package_options": {
  "components/peripherals/motor": {
    "enabled_drivers": ["drv_can_dm", "drv_uart_feetech"]
  },
  "components/peripherals/lidar": {
    "enabled_drivers": ["drv_uart_ydlidar", "drv_uart_rplidar"]
  },
  "application/native/humanoid_common": {
    "enabled_backends": ["mujoco", "whole_body"]
  }
}
```

构建时会转换为 CMake 参数，例如：`-DSROBOTIS_PERIPHERALS_MOTOR_ENABLED_DRIVERS=drv_can_dm;drv_uart_feetech`。

### options

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `parallel_jobs` | number | 并行编译任务数 |
| `auto_resolve_dependencies` | bool | 是否自动解析依赖 |

## 新增目标

1. 复制现有配置（如 `k3-com260-minimal.json`）并重命名，如 `k3-com260-myproduct.json`。
2. 修改 `board`、`product`、`description`。
3. 按需调整 `enabled_packages`（添加/删除包）。
4. 按需在 `enabled_package_options` 中为外设设置 `enabled_drivers`。
5. 执行 `lunch` 验证新目标是否出现在菜单中。

## 相关说明

- 构建系统会读取 `enabled_packages`，并自动解析包依赖，得到完整构建列表。
- 外设的 `enabled_drivers` 需与各组件 `CMakeLists.txt` 中支持的驱动名一致，具体见各外设目录。

## License

本目录文件遵循项目 LICENSE（见上级目录或本目录 LICENSE 文件）。
