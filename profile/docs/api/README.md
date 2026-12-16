# TETRA 로봇 연동 가이드 (REST API · Socket.IO)

[← 조직 소개로](../../README.md)

로봇 PC에서 도는 **웹 관제 서버**(로봇 1대용 관제)에 붙어 로봇을 읽고 움직이는 방법입니다.
현재 로봇 소프트웨어(ROS 2 Jazzy, 2026-11 배포판 `26.11.x` 이후) 기준입니다. 그보다 오래된 로봇(ROS 1 또는 MariaDB를 쓰는 예전 관제)은 [레거시 API 문서](#예전-로봇-소프트웨어)를 보세요.

> [!IMPORTANT]
> **전체 엔드포인트와 요청·응답 형식은 로봇 안의 Swagger 문서가 기준입니다**: `http://<로봇IP>/api-docs`
> 이 문서는 자주 쓰는 것만 골라 정리했습니다. 로봇 소프트웨어 버전에 따라 항목이 늘거나 바뀔 수 있습니다.

## 안전 수칙

- 비상시에는 로봇의 **물리 비상정지(EMG) 버튼**을 누르세요. API의 이동 취소·웹 비상정지는 소프트웨어 명령이며 안전 장치를 대신하지 않습니다.
- 로봇은 외부망과 분리된 네트워크(전용 AP·VLAN)에서 운용하고, 80번 포트를 인터넷에 열지 마세요.
- 처음에는 주변을 비우고 0.1 m/s 이하로 시험하세요. 명령은 웹 화면·멀티관제·직접 만든 코드 중 **한 곳에서만** 보내세요.

## 1. 접속

| 항목 | 값 |
|:--|:--|
| 주소 | `http://<로봇IP>` (포트 80) |
| REST | JSON, 위 주소 바로 아래 경로 (예: `GET http://<로봇IP>/info`) |
| 실시간 | **Socket.IO 4** (서버 4.7.2), 같은 주소. 일반 WebSocket 클라이언트로는 연결되지 않습니다 |
| API 문서 | `http://<로봇IP>/api-docs` (Swagger UI) |
| 버전 확인 | `GET /info` 의 `version`(배포판, 예 `26.11.3`)과 `api_level`(REST·소켓 모양의 호환 단계) |

## 2. 인증

| 요청 | 로그인 필요? |
|:--|:--|
| 상태 조회 (`GET`) | 대부분 필요 없음 (사용자 정보·DB 백업 같은 민감한 조회는 예외) |
| 로봇 제어·설정 변경 (`POST`·`PUT`·`DELETE`) | **필요** — `Authorization: Bearer <access_token>` |
| Socket.IO 구독 | 필요 없음 |
| Socket.IO 제어 이벤트 (`robot:cmd_velocity` 등) | **필요** — 연결할 때 `auth: { token: "<access_token>" }` |

- 토큰은 `POST /auth/token` (OAuth2 password grant)으로 받습니다. 요청 형식과 클라이언트 정보는 Swagger 문서의 `auth` 항목을 보세요.
- 로봇의 첫 로그인은 `admin` 계정 + 공장 기본 비밀번호이고, **새 비밀번호로 바꾸기 전에는 제어 요청이 `403 PASSWORD_CHANGE_REQUIRED`** 로 막힙니다. 웹 화면에서 먼저 비밀번호를 바꾸세요.
- 관리자 설정에서 로그인을 끄면(`use_login`) 로봇 제어는 토큰 없이 받습니다. 관리자 설정 변경은 계속 관리자 토큰이 필요합니다.
- 관리자 설정 요청에 일반 계정 토큰을 쓰면 `403 ADMIN_REQUIRED` 입니다.

## 3. 5분 연결 테스트 (읽기 전용)

로봇이 움직이지 않는 테스트입니다. `192.168.50.2` 를 로봇 IP로 바꾸세요.

```bash
curl http://192.168.50.2/mode
# {"mode":"NAV","continue_map":null}

curl -s http://192.168.50.2/info | head -c 400
```

```js
// battery.mjs — npm install socket.io-client@4 → node battery.mjs (종료: Ctrl+C)
import { io } from "socket.io-client";

const socket = io("http://192.168.50.2");
socket.on("connect", () => console.log("연결됨"));
socket.on("robot:battery", (data) => console.log("배터리:", data.battery, "%"));
socket.on("robot:emg", (data) => console.log("비상정지:", data.emg));
```

## 4. 자주 쓰는 REST API

### 상태·모드

| 요청 | 설명 |
|:--|:--|
| `GET /info` | 로봇 상태·옵션 전체, 소프트웨어 버전(`version`, `api_level`), 로봇 크기(`robot_footprint`) |
| `GET /mode` | 현재 모드 `{ mode: "NAV" \| "MAPPING" }` |
| `PUT /mode/change/mapping` | 지도 작성(SLAM) 시작 |
| `PUT /mode/change/nav/{mapId}` | 그 지도로 주행 모드 전환 |
| `GET /map/list` | 지도 목록 |
| `GET /location` | 등록된 장소 목록 (id, 이름, 좌표) |
| `GET /nav/activity` | 지금 하는 일(작업·이동·도킹)과 웹 비상정지 상태 |

### 이동

| 요청 | 설명 |
|:--|:--|
| `PUT /nav/to/{locationId}` | 등록된 장소로 이동. 실패하면 `{ result: "fail", reason, detail }` |
| `PUT /nav/pose` `{ x, y, qz?, qw? }` | 지도 좌표(m, `map` 프레임)로 이동. 방향은 쿼터니언 z·w |
| `PUT /nav/cancel` | 이동 취소 |
| `PUT /nav/pause` · `PUT /nav/resume` | 일시정지 · 재개 |
| `PUT /nav/docking` `{ id? }` | 충전 스테이션 도킹 (id: 도킹 마커 번호, 없으면 기본 스테이션) |
| `PUT /nav/estimateMyLocation` | 현재 위치 다시 추정 |
| `PUT /nav/emergency-stop` · `PUT /nav/emergency-stop/clear` | 웹 비상정지(서보 끔·이동 취소·작업 일시정지) · 해제 |

진행 상황과 결과는 소켓 `robot:result`, `robot:globalPlan`, `robot:dockResult` 로 받습니다.

### 작업(태스크)

| 요청 | 설명 |
|:--|:--|
| `GET /job` | 작업 목록 |
| `POST /job` | 작업 만들기 (여러 장소를 차례로 도는 일) |
| `PUT /job/pause` · `PUT /job/resume` · `PUT /job/skip` | 일시정지 · 재개 · 다음 단계로 |
| `DELETE /job/{jobId}` | 작업 지우기 |
| `GET /job/history` | 작업 기록 |

## 5. Socket.IO 이벤트

### 받는 이벤트 (자주 쓰는 것)

| 이벤트 | 데이터 | 내용 |
|:--|:--|:--|
| `robot:battery` | `{ battery }` | 배터리 잔량 (%) |
| `robot:power` | `{ sys_power, battery_voltage, charge_current, battery_temperature_0, … }` | 전류·전압·충전 전류·배터리 온도 |
| `robot:emg` | `{ emg }` | 비상정지 버튼 눌림 |
| `robot:bumper` | `{ bumper, expected }` | 범퍼 눌림 (`expected`: 도킹 중처럼 예상된 접촉) |
| `robot:speed` | `{ speed }` | 선속도 (m/s) |
| `robot:tf` | `{ translation, rotation }` | 지도 기준 로봇 위치·방향 |
| `robot:mode` | `{ mode }` | 모드 바뀜 (`MAPPING` · `NAV`) |
| `robot:result` | `{ result }` | 이동 결과 |
| `robot:globalPlan` · `robot:localPlan` | `{ globalPlan: [pose…] }` | 전역·지역 경로 |
| `robot:dockingStatus` | `{ status }` | 충전 단자 접촉 상태 |
| `robot:dockResult` | `{ action, ok, code, … }` | 도킹·언도킹 결과 |
| `robot:localization` | `{ state: LOCALIZED \| LOST \| UNKNOWN, … }` | 위치 추정 상태 |
| `robot:errors` | `{ errors: [{ key, code, level, … }] }` | 현재 오류 목록 (`WARNING`~`FATAL`) |
| `robot:hardwareHealth` | `{ items: [{ source, ok, … }] }` | LiDAR·IMU·구동 보드·전원 보드·카메라 상태 |
| `robot:gpio` | `{ gpio: { input0…, output0… } }` | GPIO 입출력 |
| `robot:map` | `{ header, info, data }` | 점유 격자 지도 (nav_msgs/OccupancyGrid 모양) |
| `robot:enterArea` · `robot:exitArea` | `{ type, speed }` | 감속 구역 들어감·나감 |
| `job:update` · `job:work_finish` | — | 작업 목록 바뀜 · 작업 한 바퀴 끝남 |

이 밖에 GPS, 경로 그래프 진행, 사람 따라가기, 라인 따라가기 등 70여 개 이벤트가 있습니다. 로봇 소프트웨어와 함께 배포되는 이벤트 명세를 참고하세요.

### 보내는 이벤트

| 이벤트 | 데이터 | 내용 |
|:--|:--|:--|
| `robot:cmd_velocity` | `{ linear: {x, y, z}, angular: {x, y, z} }` | 속도 명령 (조그). 로그인 필요 |

- 속도 명령은 움직이는 동안 **계속(10 Hz 정도) 보내세요.** 구동 드라이버는 명령이 0.5초 넘게 끊기면 스스로 멈춥니다. 멈출 때는 0 속도를 보내세요.
- 제어 이벤트를 토큰 없이 보내면 서버가 `auth:required` 이벤트로 알려 줍니다.
- 소켓 연결이 끊기면 서버가 그 연결이 보낸 속도 명령을 바로 0으로 돌립니다.

## 6. 다른 연동 방법

| 방법 | 언제 | 비고 |
|:--|:--|:--|
| **멀티관제** (TetraFleetManagement) | 여러 대를 한 화면에서: 배정·교통 관리·자동 충전 | 로봇마다 위 REST·Socket.IO로 붙습니다. [브라우저 데모](https://tetra-robot.github.io/fleet/) |
| **VDA 5050 3.0** (MQTT) | 다른 회사 관제(마스터 컨트롤)에 붙일 때 | 웹 관제의 관리자 설정 → VDA 5050 관제 연결. 2.x 와는 호환되지 않습니다 |
| **ROS 2 직접** | 로봇 PC 안에서 노드를 만들 때 | 토픽·서비스·액션은 [조직 소개의 ROS 2 인터페이스](../../README.md#주요-ros-2-인터페이스) |

## 예전 로봇 소프트웨어

ROS 1 Melodic 또는 예전 관제(MariaDB, 2025년 이전)를 쓰는 로봇은 아래 문서를 보세요. 엔드포인트 이름은 비슷하지만 인증 규칙과 일부 응답 모양이 다릅니다.

- [REST API 명세 v0.3.3 (2024-10-24)](../legacy/api/tetra_single_api_20241024.pdf) · [REST API 예제 (C++)](../legacy/api/ex_20241029.md)
- [WebSocket(Socket.IO) 이벤트 명세, 로봇 SW 0.3.8 (2025-02-14)](../legacy/api/websocket_20250214.md)
