# X5-3 智能车比赛项目

本项目是面向 RDK X5 智能车比赛的 ROS 2 工作空间，包含小车底盘控制、相机启动、YOLO 障碍物检测、二维码识别、运动控制和视觉大模型图像分析等功能。

## 竞赛备案信息

- 队伍名称：红薯烤地瓜
- 学校名称：武汉科技大学
- 队长姓名：都正梓
- 指导老师：段伟
- 队伍成员：都正梓、尹梓豪、沈楚航、王艺博、万佳奇
- 参赛组别：地瓜机器人智慧医疗挑战赛（本科组）
- RDK 型号：RDK X5
- 参赛模式：全自动模式

## 技术路线与系统构成

系统以 RDK X5 为核心计算平台，基于 ROS 2 组织相机、底盘和感知控制节点。相机采集环境图像后，由 YOLO 模型完成障碍物检测，二维码节点识别任务标识，视觉大模型节点分析指定图像内容；比赛控制节点融合感知结果并生成运动指令，经底盘驱动节点控制智能车完成比赛任务。

## 运行环境

- RDK X5
- Ubuntu 22.04
- ROS 2 Humble / TogetheROS Humble
- Python 3

## 目录结构

```text
.
|-- config/                 # 模型和二维码识别配置
|-- src/origincar/          # ROS 2 功能包源码
|-- API修改地址.png          # API 配置位置示意图
|-- 图像.png                 # 项目相关图片
`-- 启动文档.md              # 常用启动命令
```

主要功能包包括：

- `origincar_base`：底盘驱动与里程计
- `origincar_bringup`：相机及整车启动配置
- `origincar_competition`：比赛运动控制
- `racing_obstacle_detection_yolo`：YOLO 障碍物检测
- `qr_decoder`：二维码识别
- `image_upload_analyzer`：火山引擎 Ark 视觉模型分析

## 编译

```bash
cd ~/dev_ws
source /opt/tros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

## 运行

启动底盘节点：

```bash
ros2 launch origincar_base origincar_bringup.launch.py
```

启动比赛运动控制（包含相机和二维码识别节点）：

```bash
ros2 launch origincar_competition start.launch.py
```

启动 YOLO 障碍物检测：

```bash
ros2 launch racing_obstacle_detection_yolo racing_obstacle_detection_yolo.launch.py
```

启动上位机 WebSocket 节点：

```bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

启动视觉大模型分析节点：

```bash
pip install -U "volcengine-python-sdk[ark]"
ros2 run image_upload_analyzer image_upload_analyzer
```

使用视觉大模型功能前，请通过 ROS 2 参数或安全配置方式设置 Ark API Key。不要将真实密钥提交到代码仓库。

二维码识别需要安装 `pyzbar`：

```bash
pip install pyzbar
```

更多启动命令见 [启动文档.md](启动文档.md)。

## 注意事项

- `config/` 和功能包内的 `.bin` 文件为板端推理模型，请保留目录结构。
- 项目包含面向 ARM64 平台的第三方依赖，需在 RDK X5 上安装和运行。
- 编译生成的 `build/`、`install/` 和 `log/` 目录不纳入版本控制。
