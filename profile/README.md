<!--
  TETRA-ROBOT 조직 소개 페이지 (.github/profile/README.md)
  사양 수치 출처: TETRA 시리즈 카탈로그(2026-11), 모델별 사양서(2024-10-29), 회사 소개자료(2026-08)
  모델·현장 사진(img/models, img/field)은 카탈로그에서 뽑은 것: tetra-robot.github.io 의 scripts/build_catalog_images.py
  사양·연락처를 고치면 맨 아래 English 요약도 함께 고쳐 주세요.
-->

<div align="center">

<img src="./img/banner.svg" alt="TETRA-DSV 자율주행 이동로봇 플랫폼 — 적재 30 kg~1 t, 도킹 ±1 cm, 최고 2.0 m/s, 연속 12시간" width="100%">

**현장에 맞춰 구성하는 ROS 기반 맞춤형 자율주행 이동로봇(AMR)**

[![브라우저 데모 체험](https://img.shields.io/badge/%E2%96%B6%20%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%20%EB%8D%B0%EB%AA%A8-%EC%A7%80%EA%B8%88%20%EC%B2%B4%ED%97%98-C00000?style=for-the-badge)](https://tetra-robot.github.io/)
[![도입 문의](https://img.shields.io/badge/%EB%8F%84%EC%9E%85%C2%B7%EA%B2%AC%EC%A0%81-%EB%AC%B8%EC%9D%98%ED%95%98%EA%B8%B0-00A693?style=for-the-badge)](mailto:robotsales@hyulimatech.co.kr)

![ROS 2 Jazzy](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros&logoColor=white)
![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![ROS 1 Melodic (legacy)](https://img.shields.io/badge/ROS%201-Melodic%20%28legacy%29-lightgrey?logo=ros)

🏆 **WIS 2022 과학기술정보통신부 장관상** 수상

![TETRA-DSV M 모델 소개 영상](./img/tetra_video.gif)

[라인업](#라인업) · [브라우저 데모](#브라우저에서-바로-체험) · [현장](#현장에서) · [개발 시작하기](#개발-시작하기) · [문서](#문서) · [문의](#문의) · [English](#english)

</div>

**TETRA-DSV**(TETRA-DS V, DS5)는 (주)휴림에이텍 로봇사업부가 만드는 **맞춤형 자율주행 이동로봇(AMR, Autonomous Mobile Robot) 플랫폼**입니다. 2004년 TETRA-DS부터 20여 년간 이어 온 자율주행 연구로 완성했으며, 범용 로봇 운영체제 [ROS](https://www.ros.org/) 기반이라 현장 환경과 고객 요구에 맞춰 구성하고 다양한 애플리케이션으로 확장할 수 있습니다. 교육·연구용부터 1 t급 무인 운반까지, 물류창고·제조공장·연구실과 일반 실내 공간에서 쓰입니다.

이 조직에서 모델별 ROS 패키지와 연동 API·매뉴얼을 공개합니다.

## 한눈에 보기

| 항목 | 내용 |
|:--|:--|
| 라인업 | 교육용 EDU부터 소형 S, 범용 M, 중량물용 MH·H까지 · 적재 30 kg ~ 1 t · 연속 4 ~ 12시간 |
| 자율주행 | 2D SLAM 매핑·내비게이션, 실시간 경로 생성으로 장애물 회피 |
| 구동·센서 | 2륜 차동 구동(PMSM AC 서보) · 2D LiDAR · ToF LiDAR · RGB-D 카메라 · IMU · 범퍼·비상정지(EMG) |
| 로봇 PC | Intel 12세대 i3 · 16 GB · M.2 SSD · Wi-Fi 6E · 국산화율 80% |
| 충전 | 자동 충전 스테이션 (도킹 오차 ±1 cm) |
| 소프트웨어 | ROS 2 Jazzy · Ubuntu 24.04 (권장)<br>ROS 1 Melodic · Ubuntu 18.04 (기존 시스템) |
| 관제·연동 | 웹 싱글관제(로봇 1대) · 멀티관제(여러 대: 배정·교통·자동 충전) · REST API · Socket.IO · VDA 5050 |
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

| 모델 | 크기 (mm) | 최대 적재 | 최고 속도 | 연속 운용 | ROS 2 Jazzy (권장) | ROS 1 Melodic |
|:--|:--|--:|--:|--:|:--|:--|
| **EDU** | 492 × 460 × 294 | 60 kg | 1.5 m/s | 약 4시간 | [TETRA_ROS2_EDU](https://github.com/TETRA-ROBOT/TETRA_ROS2_EDU) | — |
| **S** | 485 × 430 × 380 | 30 kg | 2.0 m/s | 약 4시간 | [TETRA_ROS2_S](https://github.com/TETRA-ROBOT/TETRA_ROS2_S) | [TETRA-DSV_S](https://github.com/TETRA-ROBOT/TETRA-DSV_S) |
| **M** | 641 × 490 × 337 | 100 kg | 1.5 m/s | 약 8시간 | [TETRA_ROS2_M](https://github.com/TETRA-ROBOT/TETRA_ROS2_M) | [TETRA-DSV_M](https://github.com/TETRA-ROBOT/TETRA-DSV_M) |
| **MH** | 800 × 580 × 300 | 250 kg | 1.5 m/s | 약 10시간 | — | [TETRA-DSV_MH](https://github.com/TETRA-ROBOT/TETRA-DSV_MH) |
| **H** | 868 × 868 × 274 | 500 kg · 1 t | 1.2 m/s | 약 12시간 | — | [TETRA-DSV_H](https://github.com/TETRA-ROBOT/TETRA-DSV_H) |

<sub>2026년 11월 카탈로그 기준. 적재량은 평지 기준이며, H는 구동 구성에 따라 500 kg 또는 1 t입니다. 연속 운용 시간은 PC 사양·주행 조건에 따라 다릅니다.<br>
자동 충전 도킹 오차는 ±1 cm(MH·H는 각도 ±1°까지)이며, EDU는 자동 충전이 옵션입니다.<br>
표에 없는 모델(라인 도킹형 SM 등)이나 현장 맞춤 사양은 [문의](#문의)해 주세요.</sub>

<details>
<summary><b>3D로 돌려 보고 사양 비교하기</b> → <a href="https://tetra-robot.github.io/#lineup">tetra-robot.github.io</a></summary>

소개 페이지에서 6개 모델(EDU·S·M·MH·H·SM)을 3D로 돌려 보고, 모델별 센서·배터리·충전 시간을 비교할 수 있습니다.

</details>

## 브라우저에서 바로 체험

로봇도 서버도 없이, 실제 제품과 같은 관리 화면에서 가상 로봇을 움직여 볼 수 있습니다. 아무 아이디·비밀번호로 로그인하세요.

| | 데모 | 해 볼 수 있는 것 |
|:--|:--|:--|
| 🚚🚚 | **[멀티관제 데모 열기 →](https://tetra-robot.github.io/fleet/)**<br><sub>로봇 여러 대 · TetraFleetManagement</sub> | 창고 지도 위 로봇 4대에 미션 보내기 · 가장 빨리 닿을 로봇 배정 · 교통 관리 · 자동 충전 · 비상정지 · 2D/3D 지도 · 시뮬레이터 |
| 🚚 | **[싱글관제 데모 열기 →](https://tetra-robot.github.io/single/)**<br><sub>로봇 1대 · tetra_integration</sub> | 실시간 지도·배터리 · 장소·태스크·반복 작업 · 가상벽·속도 구역 · 수동 조종 · 진단 |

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

> [!TIP]
> 새로 개발한다면 **ROS 2 Jazzy**(Ubuntu 24.04) 저장소를 쓰세요. ROS 1 Melodic(Ubuntu 18.04)은 2023년 5월에 공식 지원이 끝나 기존 시스템 유지보수용으로만 권장합니다. MH·H의 ROS 2 패키지는 문의해 주세요.

## 개발 시작하기

> [!CAUTION]
> **로봇을 움직이는 코드를 실행하기 전에 꼭 읽어 주세요.**
> - 비상시에는 로봇의 **EMG(비상정지) 버튼**을 누르세요. API의 주행 취소(`PUT /nav/cancel`)는 안전 장치를 대신하지 않습니다.
> - 로봇 API(REST·Socket.IO)는 설정에 따라 인증 없이 호출될 수 있습니다. 로봇은 외부망과 분리된 네트워크(전용 AP·VLAN)에서 운용하고, 80번 포트를 인터넷에 열지 마세요.
> - 속도 명령(`robot:cmd_velocity`)은 다음 명령이 올 때까지 유지될 수 있습니다. 멈출 때는 반드시 0 속도를 보내세요.
> - 처음에는 주변을 비우고 0.1 m/s 이하로 시험하세요. 명령은 앱·관제 서버·직접 만든 코드 중 한 곳에서만 보내세요.

### ROS 2로 개발하기

Ubuntu 24.04에 [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)를 설치한 로봇 PC에서 진행합니다. 아래는 M 모델 기준이며, S·EDU는 저장소 이름만 바꾸면 됩니다.

```bash
# 1. 센서 장치 권한 (다시 로그인해야 적용됩니다)
sudo usermod -aG dialout $USER

# 2. 워크스페이스에 내려받기
source /opt/ros/jazzy/setup.bash
mkdir -p ~/ros2_ws && cd ~/ros2_ws
git clone https://github.com/TETRA-ROBOT/TETRA_ROS2_M.git src

# 3. 의존성 설치와 빌드 (rosdep·colcon이 없다면: sudo apt install ros-dev-tools)
# sudo rosdep init   # rosdep을 처음 쓰는 PC라면 한 번만
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash

# 4. 로봇 기동 (구동·센서·서비스 노드를 한 번에 실행)
ros2 launch tetra_bringup tetra_bringup.launch.py
```

LiDAR IP와 DDS(Cyclone DDS) 설정 등 자세한 절차는 각 저장소 README와 [EDU ROS 2 세팅 매뉴얼](./docs/ros/TETRA-EDU_Menual_ROS2.pdf)을 참고하세요.

### API로 연동하기: 5분 연결 테스트

로봇이 움직이지 않는 **읽기 전용** 테스트입니다. PC를 로봇과 같은 네트워크에 연결하고, 예시의 `192.168.50.2`를 로봇 IP로 바꿔 실행하세요.

**1. REST API로 현재 모드 확인**

```bash
curl http://192.168.50.2/mode
# 응답 예: {"mode":"NAV"}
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

전체 엔드포인트와 이벤트 목록은 아래 [문서](#문서)의 REST API 명세와 WebSocket(Socket.IO) 이벤트 명세에 있습니다.

## 문서

| 분류 | 문서 | 기준일 | 링크 |
|:--|:--|:--|:--|
| 사양 | M 사양서 | 2024-10-29 | [보기](./docs/spec/m/TETRA_DSV_M_specifications_241029.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/spec/m/TETRA_DSV_M_specifications_241029.pdf) |
| 사양 | S 사양서 | 2024-10-29 | [보기](./docs/spec/s/TETRA_DSV_S_specifications_241029.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/spec/s/TETRA_DSV_S_specifications_241029.pdf) |
| 하드웨어 | Control Hardware Protocol 매뉴얼 | 2024-10-29 | [보기](./docs/protocol/TETRA_DSV_control_hardware_protocol_241029.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/protocol/TETRA_DSV_control_hardware_protocol_241029.pdf) |
| ROS | ROS 1 Melodic 매뉴얼 | 2024-10-29 | [보기](./docs/ros/TETRA_DSV_ros_melodic_menual_241029.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/ros/TETRA_DSV_ros_melodic_menual_241029.pdf) |
| ROS | EDU ROS 2 Jazzy 세팅 매뉴얼 | 2026-10-08 | [보기](./docs/ros/TETRA-EDU_Menual_ROS2.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/ros/TETRA-EDU_Menual_ROS2.pdf) |
| 연동 | REST API 명세 (v0.3.3) | 2024-10-24 | [보기](./docs/restapi/tetra_single_api_20241024.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/restapi/tetra_single_api_20241024.pdf) |
| 연동 | REST API 예제 (C++) | 2024-10-29 | [보기](./docs/restapi/ex_20241029.md) |
| 연동 | WebSocket(Socket.IO) 이벤트 명세 (로봇 SW 0.3.8) | 2025-02-14 | [보기](./docs/websocket/websocket_20250214.md) |
| 앱 | 싱글관제 앱 매뉴얼 | 2024-10-28 | [보기](./docs/app/TETRA-DSV_Controller_Manual_v241028.pdf) · [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/docs/app/TETRA-DSV_Controller_Manual_v241028.pdf) |
| 앱 | 싱글관제 앱 (Android APK) v1.1.7 | 2026-11-02 | [받기](https://raw.githubusercontent.com/TETRA-ROBOT/.github/main/profile/app/tetra_v1.1.7.apk) |

## 문의

| 용도 | 연락처 |
|:--|:--|
| 도입·견적 | [robotsales@hyulimatech.co.kr](mailto:robotsales@hyulimatech.co.kr) · 070-4107-9994 |
| 기술 질문 | [GitHub Discussions](https://github.com/TETRA-ROBOT/.github/discussions) (버그 제보는 각 저장소 Issues) |
| 제품 소개·데모 | [tetra-robot.github.io](https://tetra-robot.github.io/) |
| 홈페이지 | [www.hyulimatech.co.kr](https://www.hyulimatech.co.kr) |
| YouTube | [채널 바로가기](https://www.youtube.com/channel/UCZTXzgIu6t9ZUQBHAdPTGMg) |

## 연혁

2004 **TETRA-DS** → 2007–2008 **DS2** → 2009–2010 **DS3** → 2011–2012 **DS4** → 2017–2018 **DSP** → **TETRA-DSV (DS5)**

<details>
<summary>연혁 이미지 보기</summary>

![2004년 TETRA-DS부터 TETRA-DS5까지 이어진 TETRA 시리즈와 관련 로봇 연혁](./img/tetra_history.png)

</details>

## English

**TETRA-DSV** is a customizable, ROS-based autonomous mobile robot (AMR) platform developed by the Robotics Division of HYULIM A-TECH, Korea. It continues the TETRA-DS series that began in 2004.

- Lineup from the TETRA-EDU education platform to the heavy-duty TETRA-DSV-H, with payloads from 30 kg to 1 t and 4 to 12 hours of run time
- Try it in your browser, no robot needed: [live demos](https://tetra-robot.github.io/) of the single-robot and fleet management UIs
- ROS 2 Jazzy (Ubuntu 24.04) recommended; ROS 1 Melodic (Ubuntu 18.04) for existing systems
- 2D SLAM navigation, automatic charging station (±1 cm docking), REST and Socket.IO APIs (keep robots on an isolated network)
- Find your model's repository in the [lineup table](#라인업) · Sales: [robotsales@hyulimatech.co.kr](mailto:robotsales@hyulimatech.co.kr)
