# What I Did

팀 전체 결과와 제가 맡은 일을 구분한 문서입니다.

## 맡은 일

| 영역 | 내용 | 관련 코드 |
|---|---|---|
| 웹 관제 서버 | asyncio 스레드 오류 수정, 상태 캐시, 종료 예외 처리, TF 대체 타이머 | `aip_fleet_dashboard/dashboard_server.py` |
| 웹 관제 화면 | 다크 모드, 지도 전체화면, 순찰 지점 편집 | `aip_fleet_dashboard/static/index.html` |
| 제어권 충돌 방지 | ControlLock으로 한 명만 제어 | `supervisor_node.py` |
| 보조 화면 | 세션 잠금, 키보드 제어 | `EStopPanel`, `OverridePanel`, `FleetDashboard` |
| 시뮬레이션 | 상태 신호·위치 중계 노드, 실행 스크립트 | `sim_heartbeat_node.py`, `sim_pose_relay_node.py`, `run_sim.sh` |
| 카메라·열화상 | 영상과 알림을 관제 화면에 연결 | `aip_fleet_perception` |
| 서브 차량 | 2대 구동과 팀 ROS 2 시스템 연결 | `firmware/scout`, 차량 launch |

## 팀이 만든 것

- 메인 차량 소프트웨어와 작업 환경
- Nav2·SLAM 전체 설정
- 전체 협조 주행과 순찰 정책
- 현장 네트워크 구성
