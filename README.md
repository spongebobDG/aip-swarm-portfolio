# AIP Swarm

이동 로봇 3대의 상태, 지도, 카메라 영상을 웹 화면 하나에서 보고 제어하는 ROS 2 산업 감시 로봇 관제 시스템입니다. 5인 팀 프로젝트이며, 저는 웹 관제, 카메라·열화상 연동, 서브 차량 구동을 맡았습니다.

> A 5-person ROS 2 Humble project that monitors and controls three patrol robots from one web dashboard. I worked on the web dashboard, RGB/thermal camera integration, and sub-vehicle driving.

![실제 웹 관제 화면](docs/images/dashboard_overview_current.jpg)

| 구분 | 내용 |
|---|---|
| 기간 | 2026.04–2026.06 |
| 구성 | 5인 팀, K-Digital Training 최종 프로젝트 |
| 담당 | 웹 관제(FastAPI, WebSocket), 카메라·열화상 연동, 서브 차량 2대 구동 |
| 결과 | 시뮬레이션 3대 동작, 실차는 메인 차량만 최종 시연 성공 |
| 기술 | ROS 2 Humble, Python, C++, FastAPI, WebSocket, OpenCV, ESP32, Docker |

## 시연

![웹 관제 데모](docs/videos/dashboard_demo.gif)

| 자료 | 내용 |
|---|---|
| [순찰 영상](docs/videos/aip_patrol.mp4) (5:00) | 실차 순찰 |
| [종합 영상](docs/videos/aip_project_overview.mp4) (4:44) | 프로젝트 전체 소개 |

| 메인 차량 | 직접 구동한 서브 차량 |
|---|---|
| ![메인 차량](docs/images/main_vehicle.jpg) | ![서브 차량](docs/images/custom_sub_vehicle.jpg) |
| 카메라 암과 LiDAR 장착 | LiDAR와 제어 보드 장착 |

![전체 차량 구성, 왼쪽부터 서브 차량 2대와 메인 차량](docs/images/fleet_overview.jpg)

## 최종 시연에서 배운 것

**3대를 동시에 구동하는 데는 실패했습니다.** 차량을 한 대씩 시험할 때는 문제가 없었지만, 3대가 영상을 함께 보내자 무선 대역폭이 부족해져 제어 명령과 상태 전달까지 늦어졌습니다. 최종 시연에서는 메인 차량만 정상 동작했습니다.

다시 만든다면 다음과 같이 바꾸겠습니다.

1. 제어·상태 통신과 영상 통신의 채널을 나눕니다.
2. 영상은 해상도와 프레임을 제한하고, 화면에 띄운 차량만 보냅니다.
3. 두 번째 차량을 붙이는 시점부터 통합 부하 시험을 합니다.

## 내가 맡은 일

| 영역 | 내용 |
|---|---|
| 웹 관제 | 서버의 asyncio 스레드 오류 수정, 새로 접속한 화면에 마지막 상태를 복원하는 캐시, 순찰 지점 편집, 지도 전체화면 |
| 제어권 | 여러 사람이 동시에 조작할 때 한 명만 제어하도록 하는 잠금(ControlLock) |
| 카메라 | 카메라와 열화상 영상을 ROS 2 토픽으로 바꿔 관제 화면에 표시, 고온 감지 알림 연결 |
| 서브 차량 | 서브 차량 2대 구동과 팀 ROS 2 시스템 연결 |
| 시뮬 | 상태 신호와 위치를 흉내 내는 노드를 만들어 로봇 없이 관제를 시험 |

메인 차량 소프트웨어와 전체 Nav2·SLAM 설정은 다른 팀원이 맡았습니다. 병합된 작업은 [CONTRIBUTORS.md](CONTRIBUTORS.md), 역할 경계는 [What I Did](docs/WHAT_I_DID.md)에 있습니다.

## 시스템 구조

```mermaid
flowchart TB
  subgraph "Central PC"
    Dashboard["FastAPI Web Dashboard<br/>http://localhost:18080"]
    Supervisor["supervisor_node<br/>heartbeat aggregation"]
    Watchdog["watchdog_node<br/>offline to E-Stop"]
    Coordinator["coordinator_node<br/>follower cmd_vel"]
    Perception["perception nodes<br/>RGB thermal alerts"]
  end

  subgraph "ROS2 Fleet Topics"
    FleetStatus["/fleet/status"]
    FleetOverride["/fleet/override"]
    FleetAlerts["/fleet/alerts"]
    PeerPoses["/fleet/peer_poses"]
  end

  subgraph "Vehicles"
    AIP1["aip1 main vehicle"]
    AIP2["aip2 sub vehicle"]
    AIP3["aip3 sub vehicle"]
  end

  Dashboard --> FleetOverride
  Dashboard --> FleetAlerts
  Supervisor --> FleetStatus
  Watchdog --> FleetOverride
  Coordinator --> AIP2
  Coordinator --> AIP3
  Perception --> FleetAlerts
  AIP1 --> Supervisor
  AIP2 --> Supervisor
  AIP3 --> Supervisor
  FleetStatus --> Dashboard
  FleetAlerts --> Dashboard
  PeerPoses --> Dashboard
```

제어 명령은 `twist_mux`가 우선순위에 따라 하나만 골라 차량에 보냅니다. 비상정지, 수동 조작, 협조 주행, 자율주행 순서입니다.

```mermaid
flowchart LR
  Dashboard["Dashboard override"]
  Coordinator["coordinator_node"]
  Nav2["Nav2 autonomy"]
  EStop["E-Stop"]
  Mux["twist_mux"]
  Driver["Vehicle driver / firmware"]

  EStop --> Mux
  Dashboard --> Mux
  Coordinator --> Mux
  Nav2 --> Mux
  Mux --> Driver
```

<details>
<summary>ROS 2 통신 상세</summary>

| 구분 | Node / 파일 | Topic / Service / Action | Message Type | 역할 |
|---|---|---|---|---|
| 상태 집계 | `supervisor_node` | `/<vid>/heartbeat` 구독 | `aip_fleet_msgs/FleetHeartbeat` | 차량 생존 상태 수집 |
| 상태 집계 | `supervisor_node` | `/fleet/status` 발행 | `aip_fleet_msgs/FleetStatus` | 대시보드/감시 노드용 통합 상태 |
| 안전 | `watchdog_node` | `/fleet/status` 구독 | `aip_fleet_msgs/FleetStatus` | offline 차량 감지 |
| 안전 | `watchdog_node` | `/fleet/override` 발행 | `aip_fleet_msgs/OverrideCommand` | E-Stop 명령 발행 |
| 웹관제 | `dashboard_server` | `/fleet/status`, `/fleet/alerts`, `/map`, `/fleet/peer_poses` 구독 | 복수 | 브라우저 표시용 상태 수집 |
| 웹관제 | `dashboard_server` | `/<vid>/override_cmd_vel`, `/<vid>/estop`, `/fleet/override` 발행 | `Twist`, `Bool`, `OverrideCommand` | 수동제어/E-Stop |
| 웹관제 | `dashboard_server` | `/<vid>/navigate_to_pose` ActionClient | `nav2_msgs/action/NavigateToPose` | 목표 이동 요청 |
| 자율 순찰 | `patrol_node` | `/<vid>/navigate_to_pose` ActionClient | `nav2_msgs/action/NavigateToPose` | waypoint 순찰 목표 전송 |
| 금지구역 | `keepout_zone_node` | `/fleet/keepout_zones` 구독, `/fleet/keepout_cloud` 발행 | `String`, `PointCloud2` | Nav2 costmap 장애물 주입 |
| 금지구역 | `keepout_zone_node` | costmap clear client | `nav2_msgs/srv/ClearEntireCostmap` | 구역 변경 후 costmap 초기화 |
| 비전 | `vision_pi_bridge_node` | `/<vid>/image_raw/compressed`, `/<vid>/thermal_viz`, `/fleet/alerts` 발행 | `CompressedImage`, `Image`, `PerceptionAlert` | Vision Pi HTTP 데이터를 ROS2로 변환 |
| 비전 | `central_fusion_node` | `/fleet/alerts`, `/<vid>/arm/image_raw/compressed` 구독 | `PerceptionAlert`, `CompressedImage` | RGB/thermal alert 융합 |
| 서브차량 제어 | `coordinator_node` | `/<follower>/coord_cmd_vel` 발행 | `geometry_msgs/Twist` | follower 추종 제어 명령 |
| 실차 브릿지 | `serial_bridge` | `cmd_vel` 구독, `odom` 발행 | `Twist`, `Odometry` | RPi4B와 ESP32 UART 연동 |

</details>

설계 문서: [웹 관제](docs/architecture/web-dashboard.md) · [카메라·열화상](docs/architecture/vision-camera.md) · [서브 차량 제어](docs/architecture/sub-vehicle-control.md) · [ROS 2 통신](docs/architecture/ros2-communication.md)

## 실행

시뮬레이션은 Docker로 실행합니다.

```bash
docker compose -f docker/sim/docker-compose.yml up -d --build
```

웹 관제는 <http://localhost:18080>에서 열립니다. ROS 2 Humble이 설치된 환경에서는 다음과 같이 실행합니다.

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
ros2 launch aip_fleet_sim fleet_sim.launch.py
```

<details>
<summary>문제가 생겼을 때</summary>

| 증상 | 가능한 원인 | 확인 방법 |
|---|---|---|
| 웹관제 접속 불가 | 대시보드 서버 미실행 또는 18080 포트 미노출 | `docker ps`, `curl http://localhost:18080` |
| 차량이 offline 표시 | heartbeat 미수신, DDS discovery 문제, 메시지 계약 불일치 | `ros2 topic list`, `ros2 topic echo /<vid>/heartbeat --once` |
| `/fleet/status`가 비어 있음 | supervisor가 heartbeat를 받지 못함 | `ros2 topic echo /fleet/status --once` |
| E-Stop 해제 후 다시 움직임 | `twist_mux` lock/estop latch 검증 부족 | `/<vid>/estop`, `/<vid>/estop_lock`, `/<vid>/cmd_vel` 확인 |
| 맵이 안 보임 | `/map`, `/map_static`, `/fleet/map_ready` 미발행 | `ros2 topic echo /fleet/map_ready --once` |
| 위치 마커가 안 보임 | TF 또는 `/fleet/peer_poses` 미수신 | `ros2 topic echo /fleet/peer_poses --once`, TF 확인 |
| 비전 화면이 안 보임 | image topic 미수신, Vision Pi URL 불일치 | `ros2 topic list | grep image`, Vision Pi HTTP URL 확인 |
| Docker sim build 실패 | 의존성 설치 문제, Python syntax 문제, Docker cache 문제 | `docker logs aip_sim`, `colcon build` 로그 확인 |

</details>

## 검증 상태

| 항목 | 결과 |
|---|---|
| 시뮬레이션 | 3대 상태·지도·위치 표시, 데모 주행 확인 (2026-07-22) |
| 자동 테스트 | supervisor·simulation 56개 통과 |
| 실차 개별 구동 | 차량별 구동 확인 |
| 실차 3대 동시 구동 | **실패**, 무선 대역폭 부족 |
| YOLO 화재 탐지 | 연동 코드만 있고 정확도는 측정하지 않음 |

자세한 내용은 [검증 범위와 한계](docs/TEST_AND_LIMITATIONS.md)에 있습니다.

---

전체 포트폴리오: [Robotics Software Portfolio](https://github.com/spongebobDG/robotics-software-portfolio)
