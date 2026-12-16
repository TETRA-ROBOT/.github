# TETRA 시리즈 사양

[← 조직 소개로](../../README.md)

TETRA 시리즈 카탈로그(2026-11)를 기준으로 정리한 모델별 사양입니다. 원본은 [카탈로그 PDF](../intro/TETRA-Series_Catalog_261111.pdf)에 있습니다.
모든 모델은 **같은 ROS 2 Jazzy 코드**로 움직이고, 로봇마다 설정 한 줄로 모델을 고릅니다.

> 사양은 구성과 옵션에 따라 다릅니다. 적재량은 평지 기준이고, 연속 운용 시간은 PC 사양과 주행 조건에 따라 달라집니다. 현장 맞춤 사양은 [문의](../../README.md#문의)해 주세요.

## 한눈에 비교

| 항목 | EDU | S | M | MH | H |
|:--|:--|:--|:--|:--|:--|
| 용도 | 교육·연구용 | 소형·고속형 | 범용 기본형 | 중량물 운반형 | 대형 중량물 운반형 |
| 크기 (L × W × H, mm) | 492 × 460 × 293.7 | 485 × 430 × 380 | 641 × 490 × 337 | 800 × 580 × 300 | 868 × 868 × 274 |
| 회전 반경 | 822 mm | 714 mm | 906 mm | 972 mm | 1,227 mm |
| 자체 중량 | 약 23 kg | 약 28 kg | 약 45 kg | 약 80 kg | 약 90 kg |
| 최대 적재 | 60 kg | 30 kg | 100 kg | 250 kg | 500 kg · 1,000 kg |
| 최고 속도 | 1.5 m/s | 2.0 m/s | 1.5 m/s | 1.5 m/s | 1.2 m/s |
| 구동 모터 | 100 W · 23–29 V | 100 W · 23–29 V | 100 W · 23–29 V | 200 W · 46–58 V | 200 W · 46–58 V |
| 2D LiDAR | VL-R270 1개 (전방 270°) | SICK TiM571 1개 (전방 270°) | SICK TiM571 1개 (전방 270°) | SICK TiM571 2개 (360°) | SICK TiM571 2개 (360°) |
| ToF LiDAR | — | CygLiDAR D2 | CygLiDAR D2 | — | — |
| RGB-D 카메라 | Intel RealSense D435 (옵션) | Intel RealSense D435 | Intel RealSense D435 | Intel RealSense D435 | Intel RealSense D435 |
| IMU | iAHRS (옵션) | iAHRS | iAHRS | iAHRS | iAHRS |
| 범퍼 / 비상정지 | 전방 1CH / EMG 1CH | 전방 1CH / EMG 1CH | 전방 1CH / EMG 1CH | 전·후방 각 1CH / EMG 2CH | 전·후방 각 1CH / EMG 2CH |
| 배터리 | Li-ion 25 V 17 Ah (35 Ah 옵션) | Li-ion 25 V 17 Ah | Li-ion 25 V 35 Ah | Li-ion 50 V 35 Ah (50 Ah) | Li-ion 50 V 50 Ah |
| 연속 운용 | 약 4시간 | 약 4시간 | 약 8시간 | 약 10시간 | 약 12시간 |
| 충전 전류 (수동 / 자동) | 10 A / 10 A (자동 옵션) | 10 A / 10 A | 10 A / 10 A | 20 A / 20 A | 20 A / 20 A |
| 충전 시간 (80%까지) | 100분 | 100분 | 180분 | 80분 | 90분 |
| 지점 이동 오차 | ±10 cm | ±10 cm | ±10 cm | ±10 cm | ±10 cm |
| 충전 도킹 오차 | ±1 cm (옵션) | ±1 cm | ±1 cm | ±1 cm / ±1° | ±1 cm / ±1° |

<sub>지점 이동 오차는 ROS 파라미터 설정에 따라 달라질 수 있습니다. H의 1,000 kg은 고하중 구동 구성 기준입니다.</sub>

## 모든 모델 공통

| 항목 | 내용 |
|:--|:--|
| 구동 방식 | 2륜 차동 구동 (2-Wheel Differential Drive) |
| 모터 | PMSM 모터 (3상 AC 서보) · 엔코더 10,000 PPR(4체배) × 20:1 감속기 → 바퀴 1회전 200,000 펄스 |
| 로봇 PC | Intel 12세대 i3 · DDR4 16 GB · M.2 SSD 128 GB |
| 무선 | M.2 Wi-Fi Intel AX210NGW (Wi-Fi 6E) |
| 운영체제 | Ubuntu 24.04 LTS · ROS 2 Jazzy |
| 제어 보드 | C-BOX: 구동 보드(바퀴·오도메트리) + 전원 보드(배터리·비상정지·GPIO·초음파), 로봇 PC와 RS232 연결 |
| 자율주행 | 2D SLAM 지도 작성 · Nav2 자율주행 · 실시간 경로 생성으로 장애물 회피 |
| 관제 | 로봇 PC의 웹 관제(브라우저로 접속) · 멀티관제 · REST API · Socket.IO · VDA 5050 |

## 그 밖의 모델과 옵션

| 구분 | 내용 |
|:--|:--|
| **TETRA-DSV-SM** (라인 도킹형) | 492 × 460 × 342 mm · 최대 적재 60 kg · 1.5 m/s · Li-ion 25 V 17/35 Ah. 라인 추출 기반 도킹. 2026-08 회사 소개자료 기준 |
| 모바일 매니퓰레이터 | MH 위에 리프트·토르소·협동로봇 팔(선택)을 얹은 구성 |
| 리프트 · 컨베이어 · 팬틸트 | 현장 요구에 맞춰 상부 모듈 구성 (문의) |

## 함께 보기

- [TETRA 시리즈 카탈로그 (2026-11)](../intro/TETRA-Series_Catalog_261111.pdf): 모델별 치수도 포함
- [Control Hardware Protocol 매뉴얼](../hardware/TETRA_DSV_control_hardware_protocol_241029.pdf): 구동·전원 보드 RS232 통신 규격
- [로봇 연동 가이드](../api/README.md): REST API · Socket.IO
- 2024년 사양서(M·S, ROS 1 시절 구성)는 [레거시 문서](../legacy/spec/)에 남겨 두었습니다.
