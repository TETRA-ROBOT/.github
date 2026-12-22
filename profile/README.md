<!--
  TETRA-ROBOT 조직 소개 페이지 (.github/profile/README.md)
  사양 수치 출처: TETRA 시리즈 카탈로그(2026-11) → docs/spec/README.md 에 모델별 전체 사양
  소프트웨어 구성 출처: tetra_integration(ros/src 서브모듈 6개 + TetraSingleManagement), 2026-12 기준
  HOVIS·HerkuleX 출처: hovis.co.kr 사용자 가이드, herkulex-playground·herkulex_buddy·hovis-studio·hovis-app 저장소
  모델·현장 사진(img/models, img/field)은 카탈로그에서 뽑은 것: tetra-robot.github.io 의 scripts/build_catalog_images.py
  사양·연락처를 고치면 docs/spec/README.md 와 맨 아래 English 요약도 함께 고쳐 주세요.
-->

<div align="center">

<img src="./img/banner.svg" alt="TETRA-DSV 자율주행 이동로봇 플랫폼 — 적재 30 kg~1 t, 도킹 ±1 cm, 최고 2.0 m/s, 연속 12시간" width="100%">

**현장에 맞춰 구성하는 ROS 2 기반 맞춤형 자율주행 이동로봇(AMR)**

[![브라우저 데모 체험](https://img.shields.io/badge/%E2%96%B6%20%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%20%EB%8D%B0%EB%AA%A8-%EC%A7%80%EA%B8%88%20%EC%B2%B4%ED%97%98-C00000?style=for-the-badge)](https://tetra-robot.github.io/)
[![도입 문의](https://img.shields.io/badge/%EB%8F%84%EC%9E%85%C2%B7%EA%B2%AC%EC%A0%81-%EB%AC%B8%EC%9D%98%ED%95%98%EA%B8%B0-00A693?style=for-the-badge)](mailto:robotsales@hyulimatech.co.kr)

![ROS 2 Jazzy](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros&logoColor=white)
![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-autonomous%20navigation-4B8BBE)
![VDA 5050](https://img.shields.io/badge/VDA%205050-3.0-00A693)
![License Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)

🏆 **WIS 2022 과학기술정보통신부 장관상** 수상

![TETRA-DSV M 모델 소개 영상](./img/tetra_video.gif)

[라인업](#라인업) · [데모](#브라우저에서-바로-체험) · [현장](#현장에서) · [소프트웨어](#소프트웨어-구성) · [개발](#개발-시작하기) · [HOVIS·HerkuleX](#hovis--herkulex) · [문서](#문서) · [문의](#문의) · [English](#english)

</div>

**TETRA-DSV**(TETRA-DS V, DS5)는 (주)휴림에이텍 로봇사업부가 만드는 **맞춤형 자율주행 이동로봇(AMR, Autonomous Mobile Robot) 플랫폼**입니다. 2004년 TETRA-DS부터 20여 년간 이어 온 자율주행 연구로 완성했으며, [ROS 2](https://docs.ros.org/en/jazzy/) 기반이라 현장 환경과 고객 요구에 맞춰 구성하고 다양한 애플리케이션으로 확장할 수 있습니다. 교육·연구용부터 1 t급 무인 운반까지, 물류창고·제조공장·연구실과 일반 실내 공간에서 쓰입니다.

이 조직에서는 TETRA의 **ROS 2 패키지**(역할별 저장소)와 **Android 관제 앱**, 연동 문서와 매뉴얼, 그리고 스마트 서보 **HerkuleX**·교육용 로봇 **HOVIS**의 오픈소스 앱을 공개합니다.

## 한눈에 보기

| 항목 | 내용 |
|:--|:--|
| 라인업 | 교육용 EDU부터 소형 S, 범용 M, 중량물용 MH·H까지 · 적재 30 kg ~ 1 t · 연속 4 ~ 12시간 |
| 소프트웨어 | **ROS 2 Jazzy · Ubuntu 24.04** · 모든 모델을 하나의 코드로 운용 (모델은 로봇마다 설정 한 줄) |
| 자율주행 | 2D SLAM 지도 작성(Cartographer · SLAM Toolbox) · 3D SLAM(RTAB-Map) · Nav2 · 실시간 장애물 회피 |
| 구동·센서 | 2륜 차동 구동(PMSM AC 서보) · 2D LiDAR · ToF LiDAR · RGB-D 카메라 · IMU · 범퍼·비상정지(EMG) |
| 로봇 PC | Intel 12세대 i3 · 16 GB · M.2 SSD · Wi-Fi 6E · 국산화율 80% |
| 충전 | 자동 충전 스테이션 (도킹 오차 ±1 cm) |
| 관제·연동 | 웹 관제(로봇 1대, 브라우저로 접속) · 멀티관제(여러 대: 배정·교통·자동 충전) · REST API · Socket.IO · VDA 5050 3.0 |
| 수상 | 과학기술정보통신부 장관상 (WIS 2022 혁신상)<br>산업통상자원부 장관상 (기계항공산업발전 유공, 2022·2024) |

<sub>모델·구성에 따라 사양이 다릅니다. EDU는 RGB-D 카메라·IMU·자동 충전이 옵션입니다.</sub>

## 라인업

<table>
<tr>
<td align="center" width="20%"><img src="./img/models/model-edu.webp" alt="TETRA-EDU" height="110"><br><b>EDU</b><br><sub>교육·연구용</sub></td>
<td align="center" width="20%"><img src="./img/models/model-s.webp" alt="TETRA-DSV-S" height="110"><br><b>S</b><br><sub>소형·고속형</sub></td>
<td align="center" width="20%"><img src="./img/models/model-m.webp" alt="TETRA-DSV-M" height="110"><br><b>M</b><br><sub>범용 기본형</sub></td>
<td align="center" width="20%"><img src="./img/models/model-mh.webp" alt="TETRA-DSV-MH" height="110"><br><b>MH</b><br><sub>중량물 운반형</sub></td>
<td align="center" width="20%"><img src="./img/models/model-h.webp" alt="TETRA-DSV-H" height="110"><br><b>H</b><br><sub>대형 중량물 운반형</sub></td>
</tr>
</table>

| 모델 | 크기 (mm) | 최대 적재 | 최고 속도 | 연속 운용 | 주요 센서 |
|:--|:--|--:|--:|--:|:--|
| **EDU** | 492 × 460 × 294 | 60 kg | 1.5 m/s | 약 4시간 | 2D LiDAR (RGB-D·IMU 옵션) |
| **S** | 485 × 430 × 380 | 30 kg | 2.0 m/s | 약 4시간 | 2D LiDAR · ToF LiDAR · RGB-D · IMU |
| **M** | 641 × 490 × 337 | 100 kg | 1.5 m/s | 약 8시간 | 2D LiDAR · ToF LiDAR · RGB-D · IMU |
| **MH** | 800 × 580 × 300 | 250 kg | 1.5 m/s | 약 10시간 | 2D LiDAR 2개(360°) · RGB-D · IMU |
| **H** | 868 × 868 × 274 | 500 kg · 1 t | 1.2 m/s | 약 12시간 | 2D LiDAR 2개(360°) · RGB-D · IMU |

<sub>2026년 11월 카탈로그 기준. 적재량은 평지 기준이며, H는 구동 구성에 따라 500 kg 또는 1 t입니다. 연속 운용 시간은 PC 사양·주행 조건에 따라 다릅니다.<br>
자동 충전 도킹 오차는 ±1 cm(MH·H는 각도 ±1°까지)이며, EDU는 자동 충전이 옵션입니다.<br>
라인 도킹형 **SM**, 리프트·로봇팔을 얹은 모바일 매니퓰레이터 등 현장 맞춤 사양은 [문의](#문의)해 주세요.</sub>

**→ [모델별 전체 사양 비교](./docs/spec/README.md)** (회전 반경 · 배터리 · 충전 시간 · 센서 모델명) · [카탈로그 PDF](./docs/intro/TETRA-Series_Catalog_261111.pdf)

<details>
<summary><b>3D로 돌려 보고 사양 비교하기</b> → <a href="https://tetra-robot.github.io/#lineup">tetra-robot.github.io</a></summary>

소개 페이지에서 6개 모델(EDU·S·M·MH·H·SM)을 3D로 돌려 보고, 모델별 센서·배터리·충전 시간을 비교할 수 있습니다.

</details>

## 브라우저에서 바로 체험

로봇도 서버도 없이, 실제 제품과 같은 관리 화면에서 가상 로봇을 움직여 볼 수 있습니다. 아무 아이디·비밀번호로 로그인하세요.

| | 데모 | 해 볼 수 있는 것 |
|:--|:--|:--|
| 🚚🚚 | **[멀티관제 데모 열기 →](https://tetra-robot.github.io/fleet/)**<br><sub>로봇 여러 대</sub> | 창고 지도 위 로봇 4대에 미션 보내기 · 가장 빨리 닿을 로봇 배정 · 교통 관리 · 자동 충전 · 비상정지 · 2D/3D 지도 · 시뮬레이터 |
| 🚚 | **[웹 관제 데모 열기 →](https://tetra-robot.github.io/single/)**<br><sub>로봇 1대</sub> | 실시간 지도·배터리 · 장소·태스크·반복 작업 · 가상벽·속도 구역 · 수동 조종 · 진단 |

<sub>데모 데이터는 브라우저 메모리에만 있고 새로고침하면 처음으로 돌아갑니다.</sub>

## 현장에서

<table>
<tr>
<td width="50%" rowspan="2"><img src="./img/field/cobot.webp" alt="TETRA 위에 협동로봇 팔과 팬틸트를 얹은 모바일 매니퓰레이터"><br><sub><b>AMR + 협동로봇 + 팬틸트</b> · 위에는 로봇팔·리프트·컨베이어를, 아래에서는 TETRA가 길을 찾습니다</sub></td>
<td width="50%"><img src="./img/field/logistics.webp" alt="물건을 싣고 이동하는 TETRA 로봇들"><br><sub><b>물류 이송 자동화</b></sub></td>
</tr>
<tr>
<td><img src="./img/field/factory.webp" alt="공장 바닥에서 상자를 싣고 이동하는 TETRA"><br><sub><b>제조 현장 운반</b></sub></td>
</tr>
<tr>
<td><img src="./img/field/expo.webp" alt="사람이 많은 전시장 통로를 주행하는 TETRA"><br><sub><b>전시장 장시간 주행 검증</b> · 사람 많은 통로에서 연속 주행</sub></td>
<td><img src="./img/field/edu.webp" alt="교육 실습장에 배치된 TETRA"><br><sub><b>교육·실습용 AMR</b></sub></td>
</tr>
</table>

## 소프트웨어 구성

2026년부터 TETRA 소프트웨어는 **모델별 저장소를 하나로 합치고, 하는 일에 따라 저장소를 나눴습니다.** EDU·S·SM·M·MH·H 6종이 같은 코드로 움직이고, 모델은 로봇마다 설정 파일 한 줄로 고릅니다.

```text
브라우저 (PC · 태블릿 · 휴대폰)
   │  http://<로봇IP>
웹 관제 ── 화면(Vue 3) + API 서버(REST · Socket.IO · VDA 5050)
   │
ROS 2 Jazzy ── tetra_config(브링업·SLAM·Nav2) · tetra_util(도킹·보정·재위치 추정)
   │            tetra_description(URDF) · tetra_dependency(센서 드라이버)
드라이버 ──── tetra_driver ── RS232 30 Hz ──▶ 구동 보드 · 전원 보드 (C-BOX)
```

### 공개 ROS 2 패키지 (Apache-2.0)

| 저장소 | 하는 일 | 주요 패키지 |
|:--|:--|:--|
| ⚙️ [**tetra_driver**](https://github.com/TETRA-ROBOT/tetra_driver) | 구동 보드(바퀴·오도메트리), 전원 보드(배터리·비상정지·GPIO·초음파) 드라이버 | `tetra_wheel_driver` · `tetra_power_driver` · `tetra_serial` · 가상 보드 |
| 🗺 [**tetra_config**](https://github.com/TETRA-ROBOT/tetra_config) | 모델별 브링업 런치, SLAM·Nav2 파라미터 | `tetra_bringup` · `tetra_navigation2` · `tetra_cartographer` · `tetra_rtabmap` · `tetra_lio_sam` |
| 🤖 [**tetra_description**](https://github.com/TETRA-ROBOT/tetra_description) | 모델별 URDF, 센서 장착 위치, 3D 메쉬 | `tetra_description` · `herkulex_description` |
| 🔌 [**tetra_util**](https://github.com/TETRA-ROBOT/tetra_util) | 자동 충전 도킹, 보정, 재위치 추정 등 부가 기능 | `tetra_docking` · `tetra_relocalization` · `tetra_odom_calibration` · `tetra_camera_calibration` · `tetra_line_follow` · `tetra_person_follow` |
| 🧪 [**tetra_lab**](https://github.com/TETRA-ROBOT/tetra_lab) | Gazebo 시뮬레이션, GPIO 컨트롤러, 실험 기능 | `robot_gazebo_sim` · `tetra_gpio_controller` · `tetra_mmwave_radar` |

### 공개 앱 (Apache-2.0)

| 저장소 | 하는 일 | 받기 |
|:--|:--|:--|
| 📱 [**TetraAndroid**](https://github.com/TETRA-ROBOT/TetraAndroid) | 휴대폰·태블릿에서 웹 관제·멀티관제를 여는 앱. 로봇 IP 검색, 휴대폰 알림, 비상용 조이스틱 ([사용법](./docs/app/README.md#12-휴대폰에서-쓰기-android-앱)) | [Android APK](https://github.com/TETRA-ROBOT/TetraAndroid/releases/latest) |

### 로봇과 함께 제공

아래 구성은 납품 로봇 PC에 설치되어 나갑니다. 소스 접근이 필요하면 [문의](#문의)해 주세요.

| 구성 | 하는 일 |
|:--|:--|
| **tetra_integration** | 위 패키지와 웹 관제를 묶은 통합 워크스페이스. 설치·빌드·실행·현장 업데이트 스크립트 |
| **tetra_dependency** | 외부 센서 드라이버(SICK · Kanavi · Livox · RealSense · CygLiDAR · AprilTag · iAHRS · HerkuleX · GPS)와 TETRA 메시지·서비스 정의(`interfaces`) |
| **웹 관제** (TetraSingleManagement) | 로봇 1대 관제: 지도 작성, 장소·작업 예약, 경로 그래프, 진단, 업데이트 |
| **멀티관제** (TetraFleetManagement) | 여러 대 관제: 미션 배정, 교통 관리, 자동 충전, 엘리베이터·문 연동, VDA 5050 로봇 |

<details>
<summary><b>예전 모델별 저장소 (레거시)</b></summary>

2026년 통합 이전의 모델별 저장소입니다. 새 기능은 들어가지 않으며, 이미 납품된 로봇의 유지보수용으로 남겨 둡니다. 새로 개발한다면 위 통합 구성을 쓰세요.

| 세대 | 저장소 | 환경 |
|:--|:--|:--|
| ROS 2 (모델별) | [TETRA_ROS2_EDU](https://github.com/TETRA-ROBOT/TETRA_ROS2_EDU) · [TETRA_ROS2_S](https://github.com/TETRA-ROBOT/TETRA_ROS2_S) · [TETRA_ROS2_M](https://github.com/TETRA-ROBOT/TETRA_ROS2_M) | ROS 2 Jazzy · Ubuntu 24.04 |
| ROS 1 | [TETRA-DSV_S](https://github.com/TETRA-ROBOT/TETRA-DSV_S) · [TETRA-DSV_M](https://github.com/TETRA-ROBOT/TETRA-DSV_M) · [TETRA-DSV_MH](https://github.com/TETRA-ROBOT/TETRA-DSV_MH) · [TETRA-DSV_H](https://github.com/TETRA-ROBOT/TETRA-DSV_H) | ROS 1 Melodic · Ubuntu 18.04 (2023년 5월 공식 지원 종료) |

ROS 1 로봇의 매뉴얼과 API 문서는 [레거시 문서](#레거시-문서)에 있습니다.

</details>

## 개발 시작하기

> [!CAUTION]
> **로봇을 움직이는 코드를 실행하기 전에 꼭 읽어 주세요.**
> - 비상시에는 로봇의 **EMG(비상정지) 버튼**을 누르세요. API의 이동 취소(`PUT /nav/cancel`)와 웹 화면의 비상정지는 소프트웨어 명령이며 안전 장치를 대신하지 않습니다.
> - 로봇은 외부망과 분리된 네트워크(전용 AP·VLAN)에서 운용하고, 80번 포트를 인터넷에 열지 마세요. 첫 로그인 후 **공장 기본 비밀번호를 꼭 바꾸세요.**
> - 속도 명령(`robot:cmd_velocity`)은 움직이는 동안 계속 보내고, 멈출 때는 0 속도를 보내세요.
> - 처음에는 주변을 비우고 0.1 m/s 이하로 시험하세요. 명령은 웹 화면·관제 서버·직접 만든 코드 중 한 곳에서만 보내세요.

### 로봇 켜고 웹 관제 접속하기

납품 로봇에는 통합 워크스페이스가 `~/tetra_integration` 에 설치되어 있습니다. 로봇 PC 터미널에서:

```bash
cd ~/tetra_integration
./scripts/start_real_robot.sh start      # 브링업 + 웹 관제 서버 시작 (status · logs · restart · stop)
./scripts/setup_robot.sh --check         # 모델·LiDAR IP·DDS 설정 점검 (아무것도 바꾸지 않음)
```

같은 네트워크의 PC·태블릿·휴대폰 브라우저에서 **`http://<로봇IP>`** 로 접속합니다. 첫 로그인은 `admin` + 공장 기본 비밀번호이고, 바로 새 비밀번호로 바꿔야 합니다. 화면 사용법은 [웹 관제 사용 설명서](./docs/app/README.md), 원격 데스크톱·핫스팟 설정은 [네트워크 설정 매뉴얼](./docs/setup/TETRA_Network_Setup_Manual_261105.pdf)을 보세요.

ROS 2만 따로 띄워 점검할 때:

```bash
source /opt/ros/jazzy/setup.bash && source ~/tetra_integration/ros/install/setup.bash
ros2 launch tetra_bringup tetra_bringup.launch.py robot_model:=m      # 모델: m · h · edu · mh · s · sm
```

### 주요 ROS 2 인터페이스

로봇 PC 안에서 직접 노드를 만들 때 쓰는 이름입니다 (2026-11 실기 TETRA-M 기준).

| 종류 | 이름 | 타입 | 내용 |
|:--|:--|:--|:--|
| 토픽 | `/odom` | `nav_msgs/msg/Odometry` | 바퀴 오도메트리, 30 Hz |
| 토픽 | `/scan` | `sensor_msgs/msg/LaserScan` | 2D LiDAR |
| 토픽 | `/imu/data` | `sensor_msgs/msg/Imu` | IMU, 약 100 Hz |
| 토픽 | `/tetra_battery` | `std_msgs/msg/Int32` | 배터리 잔량 (%), 30 Hz |
| 토픽 | `/emg_state` · `/bumper_data` | `std_msgs/msg/Int32` | 비상정지 버튼 · 범퍼 |
| 토픽 | `/docking_status` | `std_msgs/msg/Int32` | 충전 단자 접촉 |
| 토픽 | `/cmd_vel_manual` | `geometry_msgs/msg/Twist` | 수동 속도 명령 (Nav2는 `/cmd_vel_nav2`) |
| 액션 | `/navigate_to_pose` · `/navigate_through_poses` | `nav2_msgs/action/…` | 지점 이동 |
| 액션 | `/dock_robot` · `/undock_robot` | `nav2_msgs/action/DockRobot` · `UndockRobot` | 자동 충전 도킹 |
| 서비스 | `/servo_cmd` | `interfaces/srv/Servo` | 서보 켜기·끄기 |

전체 토픽·서비스 목록과 모델별 런치는 [tetra_config](https://github.com/TETRA-ROBOT/tetra_config) · [tetra_driver](https://github.com/TETRA-ROBOT/tetra_driver) README에 있습니다.

<sub>공개 저장소만으로 전체 워크스페이스를 빌드하려면 `tetra_dependency`(외부 드라이버와 `interfaces` 메시지)가 함께 필요합니다. 로봇과 함께 제공되며, 따로 필요하면 문의해 주세요.</sub>

### API로 연동하기: 5분 연결 테스트

로봇이 움직이지 않는 **읽기 전용** 테스트입니다. PC를 로봇과 같은 네트워크에 연결하고, 예시의 `192.168.50.2`를 로봇 IP로 바꿔 실행하세요.

**1. REST API로 현재 모드 확인** · 상태 조회는 로그인 없이 됩니다.

```bash
curl http://192.168.50.2/mode
# 응답 예: {"mode":"NAV","continue_map":null}
```

**2. Socket.IO로 실시간 배터리 받기** · 로봇은 Socket.IO 4(4.7.2)를 씁니다. 일반 WebSocket 클라이언트로는 연결되지 않습니다.

```bash
npm install socket.io-client@4
```

```js
// battery.mjs (실행: node battery.mjs, 종료: Ctrl+C)
import { io } from "socket.io-client";

const socket = io("http://192.168.50.2");
socket.on("connect", () => console.log("연결됨"));
socket.on("robot:battery", (data) => console.log("배터리:", data.battery));
```

로봇을 움직이는 요청에는 로그인 토큰이 필요합니다. 인증 방법, 자주 쓰는 엔드포인트, 이벤트 목록은 **[로봇 연동 가이드](./docs/api/README.md)** 에, 전체 명세는 로봇의 `http://<로봇IP>/api-docs`(Swagger)에 있습니다.

## HOVIS · HerkuleX

휴림에이텍 로봇사업부는 TETRA 외에도, 동부로봇 시절부터 이어 온 **스마트 서보 HerkuleX**와 **교육용 휴머노이드 HOVIS**를 만듭니다. TETRA-MH의 카메라 팬틸트도 HerkuleX로 움직입니다.

<table>
<tr>
<td align="center" width="25%"><img src="./img/hovis/hovis-lite.webp" alt="HOVIS Lite 휴머노이드 로봇" height="150"><br><b>HOVIS Lite</b><br><sub>16~20 자유도 교육용 휴머노이드</sub></td>
<td align="center" width="25%"><img src="./img/hovis/hovis-fighter.webp" alt="HOVIS Fighter 격투형 휴머노이드 로봇" height="150"><br><b>HOVIS Fighter</b><br><sub>17 자유도 격투형, 앱으로 조종</sub></td>
<td align="center" width="25%"><img src="./img/hovis/herkulex-drs-0101.webp" alt="HerkuleX DRS-0101 스마트 서보" height="120"><br><b>HerkuleX DRS-0101 · 0201</b><br><sub>소형 스마트 서보</sub></td>
<td align="center" width="25%"><img src="./img/hovis/herkulex-drs-0602.webp" alt="HerkuleX DRS-0602 스마트 서보" height="120"><br><b>HerkuleX DRS-0401 ~ 0602</b><br><sub>중·대형 고토크·고속형</sub></td>
</tr>
</table>

**HerkuleX**는 위치·속도 제어, 온도·전압 같은 상태 피드백, LED, 여러 개를 한 줄로 잇는 데이지 체인을 갖춘 스마트 서보입니다. 1축 장치부터 팬틸트·로봇팔·4족·6족 보행로봇까지 만들 수 있습니다. **HOVIS** 키트는 C·AVR·비주얼 로직(블록) 커리큘럼과 12종 응용 모델을 함께 제공합니다.

### 오픈소스 앱 (Apache-2.0)

<img src="./img/hovis/herkulex-playground.webp" alt="HerkuleX 놀이터 앱의 놀기 화면: 서보 세 개의 각도 다이얼과 LED 색 버튼" width="100%">

| 앱 | 하는 일 | 받기 |
|:--|:--|:--|
| 🤖 [**HerkuleX 놀이터**](https://github.com/TETRA-ROBOT/herkulex-playground) | HerkuleX 서보를 돌리고, LED를 켜고, 손으로 자세를 잡아 춤을 가르치는 어린이·초보자용 데스크톱 앱. 서보 없이 **가상 서보**로 연습하고, 전문가 모드에서 레지스터 표·실시간 그래프·패킷 창을 씁니다 | [Windows · Ubuntu](https://github.com/TETRA-ROBOT/herkulex-playground/releases/latest) |
| 🐢 [**herkulex_buddy**](https://github.com/TETRA-ROBOT/herkulex_buddy) | HerkuleX를 **ROS 2 Jazzy**와 파이썬으로 다루는 입문 패키지. `buddy.move(1, 45)` 한 줄로 시작해 1축 손 흔들기부터 12축 6족 보행까지 예제가 있고, 놀이터 앱에서 만든 동작을 재생합니다 | [소스](https://github.com/TETRA-ROBOT/herkulex_buddy) |
| 🎬 [**HOVIS Studio**](https://github.com/TETRA-ROBOT/hovis-studio) | HOVIS 모션을 **3D로 만들고 시뮬레이션**하고, 블록으로 프로그래밍해서 로봇(DRC-005T)에 바로 넣는 앱. DR-SIM 파일 호환, 1~20 자유도 가상 로봇 내장 | [Windows · Ubuntu](https://github.com/TETRA-ROBOT/hovis-studio/releases/latest) |
| 🎮 [**HOVIS 앱**](https://github.com/TETRA-ROBOT/hovis-app) | 휴대폰으로 HOVIS를 블루투스로 조종하는 앱. 리모컨·파이터 화면, 모션·태스크 실행, 로봇 없이 써 보는 체험 모드 | [Android APK](https://github.com/TETRA-ROBOT/hovis-app/releases/latest) |

HOVIS·HerkuleX 매뉴얼, 조립 설명서, DR-SIM·DR-Visual Logic·HerkuleX Manager 같은 기존 프로그램은 **[휴림에이텍 사용자 가이드 (hovis.co.kr)](http://www.hovis.co.kr)** 에서 받을 수 있습니다.

## 문서

### 소개·사양

| 문서 | 기준일 | 링크 |
|:--|:--|:--|
| TETRA 시리즈 카탈로그 (전 모델 사양·치수도) | 2026-11-11 | [보기](./docs/intro/TETRA-Series_Catalog_261111.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/intro/TETRA-Series_Catalog_261111.pdf) |
| 모델별 사양 비교표 | 2026-11 | [보기](./docs/spec/README.md) |
| 휴림에이텍 & AMR 소개자료 | 2026-08-21 | [보기](./docs/intro/HYULIM-ATECH_AMR_Introduction_260821.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/intro/HYULIM-ATECH_AMR_Introduction_260821.pdf) |
| TETRA-EDU 브로슈어 | 2026-07-20 | [보기](./docs/intro/TETRA-EDU_Brochure_260720.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/intro/TETRA-EDU_Brochure_260720.pdf) |

### 설치·운영

| 문서 | 기준일 | 링크 |
|:--|:--|:--|
| 네트워크 설정 매뉴얼 (원격 데스크톱 · 핫스팟) | 2026-11-05 | [보기](./docs/setup/TETRA_Network_Setup_Manual_261105.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/setup/TETRA_Network_Setup_Manual_261105.pdf) |
| TETRA-EDU ROS 2 Jazzy 세팅 매뉴얼 (Ubuntu 설치부터) | 2026-10-27 | [보기](./docs/setup/TETRA-EDU_ROS2_Setup_Manual_261027.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/setup/TETRA-EDU_ROS2_Setup_Manual_261027.pdf) |
| **웹 관제 사용 설명서** (접속 · 지도 · 위치 · 작업 · Android 앱, 화면 그림 포함) | 2026-12-22 | [보기](./docs/app/README.md) |
| Android 앱 (웹 관제를 휴대폰에서 열기) | 최신 릴리즈 | [받기](https://github.com/TETRA-ROBOT/TetraAndroid/releases/latest) · [소스](https://github.com/TETRA-ROBOT/TetraAndroid) |

### 연동·하드웨어

| 문서 | 기준일 | 링크 |
|:--|:--|:--|
| 로봇 연동 가이드 (REST API · Socket.IO · 인증) | 2026-12 | [보기](./docs/api/README.md) |
| Control Hardware Protocol 매뉴얼 (구동·전원 보드 RS232) | 2024-10-29 | [보기](./docs/hardware/TETRA_DSV_control_hardware_protocol_241029.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/hardware/TETRA_DSV_control_hardware_protocol_241029.pdf) |
| SICK LiDAR IP 변경 매뉴얼 | 2026-07-27 | [보기](./docs/hardware/SICK_LiDAR_IP_Change_Manual_260727.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/hardware/SICK_LiDAR_IP_Change_Manual_260727.pdf) |
| 부품 교체 매뉴얼 (범퍼 · 보드 · C-BOX) | 2025-04-01 | [보기](./docs/hardware/TETRA_Parts_Replacement_Manual_250401.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/hardware/TETRA_Parts_Replacement_Manual_250401.pdf) |

<sub>SICK LiDAR 매뉴얼의 마지막 단계(런치 파일 수정)는 ROS 1 기준입니다. ROS 2 로봇은 `./scripts/setup_robot.sh <모델> --lidar-ips <IP>` 로 바꿉니다.</sub>

### 레거시 문서

ROS 1 Melodic과 예전 관제(2025년 이전 로봇 소프트웨어)용입니다.

| 문서 | 기준일 | 링크 |
|:--|:--|:--|
| ROS 1 Melodic 매뉴얼 | 2024-10-29 | [보기](./docs/legacy/ros1/TETRA_DSV_ros_melodic_menual_241029.pdf) |
| M · S 운영 매뉴얼 | 2023-10 | [M](./docs/legacy/operation/TETRA-DSV_M_Operation_Manual_231016.pdf) · [S](./docs/legacy/operation/TETRA-DSV_S_Operation_Manual_v231019.pdf) |
| M · S 사양서 | 2024-10-29 | [M](./docs/legacy/spec/TETRA_DSV_M_specifications_241029.pdf) · [S](./docs/legacy/spec/TETRA_DSV_S_specifications_241029.pdf) |
| 예전 관제 앱 매뉴얼 | 2024-10-28 | [보기](./docs/legacy/app/TETRA-DSV_Controller_Manual_v241028.pdf) |
| REST API 명세 v0.3.3 · C++ 예제 | 2024-10 | [명세](./docs/legacy/api/tetra_single_api_20241024.pdf) · [예제](./docs/legacy/api/ex_20241029.md) |
| WebSocket(Socket.IO) 이벤트 명세 (로봇 SW 0.3.8) | 2025-02-14 | [보기](./docs/legacy/api/websocket_20250214.md) |

## 문의

| 용도 | 연락처 |
|:--|:--|
| 도입·견적 | [robotsales@hyulimatech.co.kr](mailto:robotsales@hyulimatech.co.kr) · 070-4107-9994 |
| 기술 질문 | [GitHub Discussions](https://github.com/TETRA-ROBOT/.github/discussions) (버그 제보는 각 저장소 Issues) |
| 제품 소개·데모 | [tetra-robot.github.io](https://tetra-robot.github.io/) |
| HOVIS·HerkuleX 자료실 | [hovis.co.kr](http://www.hovis.co.kr) |
| 홈페이지 | [www.hyulimatech.co.kr](https://www.hyulimatech.co.kr) |
| YouTube | [채널 바로가기](https://www.youtube.com/channel/UCZTXzgIu6t9ZUQBHAdPTGMg) |

## 연혁

2004 **TETRA-DS** → 2007–2008 **DS2** → 2009–2010 **DS3** → 2011–2012 **DS4** → 2017–2018 **DSP** → **TETRA-DSV (DS5)** → 2026 ROS 2 Jazzy 통합 소프트웨어

<details>
<summary>연혁 이미지 보기</summary>

![2004년 TETRA-DS부터 TETRA-DS5까지 이어진 TETRA 시리즈와 관련 로봇 연혁](./img/tetra_history.png)

</details>

## English

**TETRA-DSV** is a customizable, ROS 2-based autonomous mobile robot (AMR) platform developed by the Robotics Division of HYULIM A-TECH, Korea. It continues the TETRA-DS series that began in 2004.

- Lineup from the TETRA-EDU education platform to the heavy-duty TETRA-DSV-H, with payloads from 30 kg to 1 t and 4 to 12 hours of run time ([full specifications](./docs/spec/README.md), Korean)
- One ROS 2 Jazzy (Ubuntu 24.04) codebase for all six models, split by role into open-source repositories: [tetra_driver](https://github.com/TETRA-ROBOT/tetra_driver), [tetra_config](https://github.com/TETRA-ROBOT/tetra_config), [tetra_description](https://github.com/TETRA-ROBOT/tetra_description), [tetra_util](https://github.com/TETRA-ROBOT/tetra_util), [tetra_lab](https://github.com/TETRA-ROBOT/tetra_lab) (Apache-2.0). The per-model repositories are legacy.
- Try it in your browser, no robot needed: [live demos](https://tetra-robot.github.io/) of the single-robot and fleet management UIs
- Nav2 navigation, 2D/3D SLAM, automatic charging station (±1 cm docking), REST, Socket.IO and VDA 5050 3.0 interfaces (keep robots on an isolated network)
- We also make **HerkuleX** smart servos and **HOVIS** educational humanoids, with open-source apps: [HerkuleX Playground](https://github.com/TETRA-ROBOT/herkulex-playground), [herkulex_buddy](https://github.com/TETRA-ROBOT/herkulex_buddy) (ROS 2), [HOVIS Studio](https://github.com/TETRA-ROBOT/hovis-studio), [HOVIS app](https://github.com/TETRA-ROBOT/hovis-app)
- Sales: [robotsales@hyulimatech.co.kr](mailto:robotsales@hyulimatech.co.kr)
