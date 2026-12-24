# Tech Stack

> 원칙: 코드나 설정 파일에서 확인되는 기술만 정리한다. 이름만 등장하거나 실행 검증이 부족한 항목은 확인 필요로 표시한다.

## 확인된 기술

| 분류 | 기술 | 근거 | 설명 수준 |
|---|---|---|---|
| Robot Middleware | ROS2 Humble, `rclpy`, `rclcpp` | `src/*/package.xml`, Python/C++ node | Topic, Service, Action 흐름 설명 가능 |
| Navigation | Nav2, SLAM Toolbox, AMCL 설정, `twist_mux` | launch/config, docs | 직접 알고리즘 구현이 아니라 연동/설정 중심 |
| ROS2 Interfaces | custom msg/srv, `geometry_msgs`, `nav_msgs`, `sensor_msgs`, `std_msgs`, `nav2_msgs` | `src/aip_fleet_msgs`, package deps | message 계약 설명 가능 |
| Dashboard Backend | FastAPI, Uvicorn, WebSocket | `aip_fleet_dashboard` | ROS2와 browser 사이 bridge 역할 |
| Dashboard Frontend | HTML, CSS, JavaScript | `src/aip_fleet_dashboard/static/index.html` | 정적 UI, Canvas, WebSocket client |
| Foxglove 보조 패널 | React, TypeScript, Foxglove extension | `src/aip_fleet_foxglove_panels` | 메인 dashboard와 별도 보조 UI |
| Vision | OpenCV, NumPy, `cv_bridge`, ROS2 Image/CompressedImage | `aip_fleet_perception`, `scout_localizer_node.py`, dashboard backend | localizer는 `cv_bridge`, 일부 perception/dashboard 경로는 직접 buffer 변환 |
| AI/Detection | Ultralytics YOLOv8 optional import | `central_fusion_node.py` | 모델/정확도는 확인 필요 |
| Simulation | Python 2D kinematic sim, Docker sim | `src/aip_fleet_sim`, `docker/sim` | 포트폴리오 데모 중심 |
| Firmware/Embedded | ESP32, PlatformIO, Arduino-style C++ | `firmware/main_agv`, `firmware/scout` | main AGV serial/motor path 확인, scout는 TODO 존재 |
| Transport/Network | FastDDS, Discovery Server config, micro-ROS Agent | `config/`, `docker/central`, docs | 운영 이력은 문서 기준 |
| Deployment | Docker, Docker Compose | `docker/sim`, `docker/central` | sim 실행과 central stack 구성 |
| Logging/Telemetry | rosbag2, InfluxDB optional | docs, telemetry package | 운영 보조 기능 |
