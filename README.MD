# X5-3 Intelligent Vehicle Competition Project

This repository contains a ROS 2 workspace for an RDK X5 intelligent vehicle competition project. It provides chassis control, camera bringup, YOLO obstacle detection, QR-code recognition, competition motion control, and vision-language model image analysis.

## Competition Registration

- Team: 红薯烤地瓜
- University: Wuhan University of Science and Technology
- Team leader: 都正梓
- Advisor: 段伟
- Team members: 都正梓, 尹梓豪, 沈楚航, 王艺博, 万佳奇
- Competition group: D-Robotics Intelligent Healthcare Challenge (Undergraduate)
- RDK model: RDK X5
- Competition mode: Fully autonomous

## Technical Approach and System Architecture

The system uses the RDK X5 as its main computing platform and ROS 2 to coordinate the camera, chassis, perception, and control nodes. Camera images are processed by a YOLO obstacle detector, a QR-code node recognizes task markers, and a vision-language model analyzes designated image content. The competition controller combines perception results into motion commands, which are executed by the chassis driver.

## Target Environment

- RDK X5
- Ubuntu 22.04
- ROS 2 Humble / TogetheROS Humble
- Python 3

## Project Layout

```text
.
|-- config/                 # Models and QR-code recognition configuration
|-- src/origincar/          # ROS 2 package sources
|-- API修改地址.png          # API configuration reference
|-- 图像.png                 # Project image
`-- 启动文档.md              # Common launch commands
```

The main packages are:

- `origincar_base`: chassis driver and odometry
- `origincar_bringup`: camera and vehicle bringup
- `origincar_competition`: competition motion control
- `racing_obstacle_detection_yolo`: YOLO obstacle detection
- `qr_decoder`: QR-code recognition
- `image_upload_analyzer`: Volcengine Ark vision analysis

## Build

```bash
cd ~/dev_ws
source /opt/tros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

## Run

Start the chassis driver:

```bash
ros2 launch origincar_base origincar_bringup.launch.py
```

Start competition control, including the camera and QR-code nodes:

```bash
ros2 launch origincar_competition start.launch.py
```

Start YOLO obstacle detection:

```bash
ros2 launch racing_obstacle_detection_yolo racing_obstacle_detection_yolo.launch.py
```

Start the rosbridge WebSocket server:

```bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

Start vision-language model analysis:

```bash
pip install -U "volcengine-python-sdk[ark]"
ros2 run image_upload_analyzer image_upload_analyzer
```

Configure the Ark API key through a ROS 2 parameter or another secure configuration method. Never commit a real API key to this repository.

QR-code recognition requires `pyzbar`:

```bash
pip install pyzbar
```

See [启动文档.md](启动文档.md) for additional launch commands.

## Notes

- The `.bin` files under `config/` and the ROS packages are inference models required on the target device.
- The repository contains ARM64-specific third-party dependencies intended for the RDK X5.
- Generated `build/`, `install/`, and `log/` directories are not tracked.
