<div align="center">

<img src="포트폴리오이미지/로고 이미지.png" alt="Savanna Logo" width="200"/>

# 🦒 Savanna — Warehouse Robotics Digital Twin

**End-to-End Logistics Automation Platform**
<br/>*ASRS 피킹 로봇 군집을 위한 풀스택 디지털 트윈 시스템*

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/ROS2_Humble-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Unity_6-100000?style=for-the-badge&logo=unity&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/gRPC-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/JAX-FF6F00?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/status-active-success.svg?style=flat-square" />
  <img src="https://img.shields.io/badge/platform-Windows_|_WSL2-blue.svg?style=flat-square" />
  <img src="https://img.shields.io/badge/robots-multi--agent-orange.svg?style=flat-square" />
  <img src="https://img.shields.io/badge/license-SSAFY-red.svg?style=flat-square" />
</p>

<br/>

<img src="포트폴리오이미지/쿼터뷰x4.gif" alt="Quarter View Simulation" width="85%"/>

</div>

<br/>

---

## 📖 프로젝트 소개

> **Savanna**는 실제 물류 창고 자동화 시스템을 가상 환경에서 완벽히 재현한 **디지털 트윈 플랫폼**입니다.
> Unity 기반 3D 시뮬레이션, ROS2 자율주행, Rust FMS 서버, 웹 대시보드, 그리고 VLA(Vision-Language-Action) ML 모델까지 — **물류 로봇 자동화의 전 영역을 아우르는 엔드투엔드 시스템**입니다.

<div align="center">

<img src="포트폴리오이미지/사바나 아키텍처.png" alt="Savanna Architecture" width="90%"/>

*Savanna 전체 시스템 아키텍처*

</div>

### ✨ 핵심 특징

<table>
<tr>
<td width="33%" align="center">

#### 🏗️ Production-Grade
**Rust + gRPC**로 구축된
고성능 · 저지연 FMS 서버

</td>
<td width="33%" align="center">

#### 🤖 Multi-Robot Fleet
**ROS2 네임스페이스** 기반
N대 로봇 동시 운용 · 교착 해결

</td>
<td width="33%" align="center">

#### 🎮 Digital Twin
**Unity 6** 물리 시뮬레이션
실제-가상 완전 동기화

</td>
</tr>
<tr>
<td width="33%" align="center">

#### 🧠 VLA Powered
**Octo · OpenVLA**
비전-언어 기반 조작 학습

</td>
<td width="33%" align="center">

#### 📊 Real-time Dashboard
**Next.js + Three.js**
실시간 3D 모니터링

</td>
<td width="33%" align="center">

#### 🗺️ SLAM + Nav2
자율 매핑 + 옴니디렉셔널
장애물 회피 · 경로 계획

</td>
</tr>
</table>

---

## 🏛️ 시스템 아키텍처

```mermaid
graph TB
    subgraph Cloud["☁️ Cloud / Server"]
        FMS["<b>FMS Server</b><br/>Rust · Tonic · Axum<br/>:8001 gRPC · :8080 HTTP"]
        DB[("PostgreSQL<br/>:5432")]
        WEB["<b>Web Dashboard</b><br/>Next.js · Three.js · Tailwind<br/>:3000"]
    end

    subgraph Robot["🤖 Robot / WSL2"]
        Client["<b>Robot Client</b><br/>giraffe_robot (Python)<br/>ROS2 ↔ gRPC"]
        Nav2["<b>Nav2 Stack</b><br/>AMCL · DWB · NavFn<br/>SLAM Toolbox"]
        VLA["<b>VLA Inference</b><br/>Octo · JAX/Flax"]
    end

    subgraph DT["🎮 Digital Twin"]
        Unity["<b>Unity 6</b><br/>35+ C# Scripts<br/>Physics · Sensors · Actuators"]
        Sim["<b>Simulation</b><br/>LiDAR · Camera · Gripper"]
    end

    WEB -. "REST · WebSocket" .-> FMS
    FMS <-. "gRPC Stream" .-> Client
    Client <-. "ROS2 Topics" .-> Unity
    Client -. "ROS2" .-> Nav2
    Client -. "inference" .-> VLA
    FMS <-. "SQL · pg_notify" .-> DB
    Unity -. "TCP-Connector" .-> Nav2

    style FMS fill:#CE422B,stroke:#fff,color:#fff
    style WEB fill:#000,stroke:#fff,color:#fff
    style Client fill:#22314E,stroke:#fff,color:#fff
    style Unity fill:#222C37,stroke:#fff,color:#fff
    style VLA fill:#FF6F00,stroke:#fff,color:#fff
    style DB fill:#4169E1,stroke:#fff,color:#fff
```

### 📡 데이터 흐름

| 방향 | 프로토콜 | 내용 |
|:---:|:---:|:---|
| 🤖 **Robot → FMS** | gRPC Stream (10Hz) | `CartStatus` — 위치, 상태, 배터리, 미션 진행도 |
| 🏢 **FMS → Robot** | gRPC Stream | `MissionCommand` — 경로 노드, E-STOP, RESUME |
| 🐍 **Sim → DB** | SQL INSERT | 세션/주문 생성 |
| 💾 **DB → FMS** | `pg_notify` | 신규 주문 이벤트 알림 |
| 🖥️ **FMS → Dashboard** | WebSocket | 실시간 카트 상태 브로드캐스트 |
| 🌐 **Dashboard → FMS** | REST API | 세션/주문/미션/재고 CRUD |
| 🎮 **Unity ↔ ROS** | ROS-TCP-Connector | 센서 데이터 · cmd_vel |

---

## 📁 프로젝트 구조

```
Digital Twin/
│
├── 🦀 FMS/                    # Fleet Management System (Rust)
│   ├── server/                #   └─ gRPC + REST 서버
│   ├── web/                   #   └─ Next.js 대시보드
│   ├── proto/                 #   └─ Protocol Buffers 정의
│   ├── docker-compose.yml     #   └─ 통합 배포
│   └── Outline.md             #   └─ 상세 아키텍처 문서
│
├── 🗺️ AMR/                    # Autonomous Mobile Robot (ROS2)
│   ├── giraffe_nav2/          #   └─ Nav2 + FMS 브릿지
│   ├── giraffe_bot_slam/      #   └─ SLAM 매핑
│   ├── maps/                  #   └─ 창고 지도 (PGM)
│   └── config/                #   └─ Nav2 파라미터 · BT XML
│
├── 🐍 giraffe/                # Robot Client Agent (Python)
│   └── giraffe_robot/         #   └─ ROS2 노드 + FMS gRPC
│       ├── fms/grpc/          #     ├─ 양방향 스트리밍
│       ├── ros/               #     ├─ Unity ↔ ROS2 브릿지
│       └── main.py            #     └─ 진입점
│
├── 🎮 logisticscipt/          # Unity Digital Twin (C#)
│   ├── ROS2/                  #   └─ 11개 ROS2 퍼블리셔/섭스크라이버
│   ├── Sensors/               #   └─ 2D/3D LiDAR, Camera
│   ├── Robot/                 #   └─ 로봇 컨트롤러 · 그리퍼
│   ├── Physics/               #   └─ 아이템 물리 · 상호작용
│   └── Python/                #   └─ P&P 시퀀서
│
├── 🦾 Robot/                  # Robot Task Scripts (Python)
│   ├── logistics_task_sequencer.py  # 11-DOF Pick & Place
│   ├── pick_and_place.py            # 그리퍼 제어
│   ├── move_robot.py                # 네비게이션 래퍼
│   └── view_camera.py               # 카메라 뷰어
│
├── 🧠 VLA_train/              # Vision-Language-Action ML
│   ├── VLA.py                 #   └─ VLAModelWrapper
│   ├── Octo_finetune.ipynb    #   └─ Octo 파인튜닝
│   ├── collect_pi0_data.py    #   └─ 데이터 수집
│   ├── convert_to_lerobot.py  #   └─ LeRobot 포맷 변환
│   └── inference.py           #   └─ 실시간 추론
│
├── 📋 진행상황/                # 팀원별 작업 로그
├── 🖼️ 포트폴리오이미지/         # 스크린샷 · 다이어그램
├── 🌐 portfolio.html          # 프로젝트 포트폴리오 페이지
└── 📊 graph_viewer.html       # ROS 그래프 시각화
```

---

## 🧩 모듈별 상세 설명

### 🦀 FMS — Fleet Management System

> **Rust로 작성된 고성능 중앙 관제 서버**

<details>
<summary><b>📂 상세 정보 펼치기</b></summary>

<br/>

**역할**: 로봇 군집 제어, 미션 디스패치, 상태 추적, 대시보드 API 제공

**기술 스택**:
- **Tonic** — gRPC 양방향 스트리밍 (카트 ↔ 서버)
- **Axum** — REST API + WebSocket (대시보드)
- **Tokio** — 비동기 런타임 (수천 개 동시 연결 처리)
- **SQLx** — PostgreSQL 비동기 드라이버
- **Protocol Buffers** — 구조화된 메시지 (CartStatus, MissionCommand)

**아키텍처 하이라이트**:
- `Receiver Module` — 로봇 상태 수신 · 이벤트 감지
- `Sender Module` — 주문에서 미션 조립 · 명령 라우팅
- `CommandRouter` — 카트별 mpsc 채널 레지스트리
- `FmsState` — `Arc<RwLock<>>` 공유 상태
- `Scheduler` — PostgreSQL LISTEN/NOTIFY 기반 자동 디스패치

**문서**:
- [`Outline.md`](FMS/Outline.md) — 전체 아키텍처
- [`PATHFINDING.md`](FMS/PATHFINDING.md) — 그래프 경로 탐색
- [`ROBOT_PATH_PLANNING.md`](FMS/ROBOT_PATH_PLANNING.md) — 미션 노드 시퀀싱
- [`api.md`](FMS/api.md) — REST 엔드포인트 명세

</details>

---

### 🗺️ AMR — Autonomous Mobile Robot

> **ROS2 Nav2 기반 자율주행 + SLAM 매핑**

<details>
<summary><b>📂 상세 정보 펼치기</b></summary>

<br/>

<div align="center">

<img src="포트폴리오이미지/3D라이다센서 Rviz 시각화.png" alt="3D LiDAR" width="70%"/>

*3D LiDAR 센서 Rviz 시각화*

</div>

**플랫폼**: WSL2 Ubuntu 22.04 + ROS2 Humble

**GiraffeBot 사양**:
| 항목 | 값 |
|:---|:---|
| **크기** | 2.0m × 2.6m (옴니디렉셔널 / Mecanum) |
| **최대 속도** | 0.8 m/s 전방향 이동 |
| **Footprint** | 2.4m × 3.0m (20cm 안전 여유) |
| **센서** | 2D LiDAR (전/후) + 3D LiDAR (Ouster OS1) |
| **제어 모드** | 회전 없는 옴니 주행 (`yaw_goal_tolerance = π`) |

**핵심 패키지**:
- `giraffe_nav2/` — Nav2 + FMS 브릿지 + 커스텀 Behavior Tree XML
- `giraffe_bot_slam/` — SLAM 매핑 + 맵 서버

**해결한 난제**:
- ✅ 옴니디렉셔널 모드 (회전 없이 횡이동)
- ✅ 로봇 Footprint 기반 충돌 방지
- ✅ 목표 지점 오버슈팅 (20Hz + 감속 튜닝)
- ✅ AMCL 위치추정 안정화

</details>

---

### 🐍 giraffe — Robot Client Agent

> **ROS2 ↔ FMS 브릿지 · Python gRPC 클라이언트**

<details>
<summary><b>📂 상세 정보 펼치기</b></summary>

<br/>

**데이터 흐름**:
```
Unity (ROS-TCP) ─→ /robot_N/odom ─→ state.py ─→ gRPC builder ─→ FMS
                                                                 ←─ MissionCommand
                                            command/handler.py ─┘
                                                ├─ control.py  (ESTOP/RESUME)
                                                └─ mission.py  (미션 업데이트)
```

**멀티 로봇 지원**:
| 프로세스 | Namespace | cart_id | Unity |
|:---:|:---:|:---:|:---:|
| 1번 | `/robot_1` | 1 | Robot_1 |
| 2번 | `/robot_2` | 2 | Robot_2 |
| N번 | `/robot_N` | N | Robot_N |

**환경변수**:
```bash
FMS_ADDRESS=j14a604.p.ssafy.io:8001
FMS_AUTH_KEY=your-secret-key
```

자세한 내용은 [`giraffe/README.md`](giraffe/README.md) 참고

</details>

---

### 🎮 logisticscipt — Unity Digital Twin

> **35+ C# 스크립트로 구현된 완전한 디지털 트윈 환경**

<details>
<summary><b>📂 상세 정보 펼치기</b></summary>

<br/>

<div align="center">

<img src="포트폴리오이미지/로봇 차체.png" alt="Robot Chassis" width="75%"/>

*GiraffeBot 차체 디자인 (Unity)*

</div>

| 모듈 | 스크립트 수 | 주요 기능 |
|:---|:---:|:---|
| **ROS2 연동** | 11 | LiDAR/Camera/Odom 퍼블리싱, cmd_vel 구독, TF, 그리퍼 |
| **센서** | 4 | GiraffeBotSensorManager, 2D/3D LiDAR, 시각화 |
| **로봇 제어** | 5 | 스폰, 그리퍼, 토트 픽업, 충돌 포워더 |
| **물리** | 2 | 아이템 질량/드래그, 선반 상호작용 |
| **플레이어/카메라** | 3 | 자유 시점, 멀티 카메라, 관전자 모드 |

**주요 기능**:
- 🎯 `ROS2CmdVelSubscriber` — TeleportRoot 옴니 주행
- 📡 `ROS2LaserScanPublisher` — 2D LiDAR 레이캐스트
- 📦 `RobotToteGripper` — 진공 흡착 메커니즘
- 🔄 `LogisticsTaskSequencer` — 미션 시퀀스 통합

</details>

---

### 🦾 Robot — Pick & Place Task Scripts

> **11-DOF 로봇 암 제어 · 비전 기반 피킹**

<details>
<summary><b>📂 상세 정보 펼치기</b></summary>

<br/>

<div align="center">

<img src="포트폴리오이미지/robot_camera.jpg" alt="Robot Camera View" width="70%"/>

*로봇 시점 카메라 뷰*

</div>

**Pick & Place 시퀀스** (13단계):
1. 주문 수신 (FMS)
2. 로봇 할당 + 선반/토트/층수 정보 전달
3. Nav2로 선반 위치 이동
4. `slot_carriage` 층 높이 정렬
5. (선택) 비전 기반 미세 정렬
6. 토트 픽업 (`vac_grip_left` 흡착)
7. 토트 당겨오기 (`tote_slide_left`)
8. 토트 스캔 (3D depth)
9. Vision/OpenCV 최적 물품 선택
10. `Camera_Gripper` 피드백 기반 그립
11. 박스 적재 (`tote_slide_right`)
12. 토트 원위치 복귀
13. 출고 지역 이동

**SCARA 2D IK** + **적응형 그리퍼 각도** + **ROS2 카메라 ON/OFF 최적화**

</details>

---

### 🧠 VLA_train — Vision-Language-Action ML

> **Octo · OpenVLA 기반 매니퓰레이션 학습**

<details>
<summary><b>📂 상세 정보 펼치기</b></summary>

<br/>

**기술 스택**:
- **JAX + Flax** — 고성능 ML 프레임워크
- **TensorFlow 2.15** — 대체 학습 백엔드
- **PyTorch 2.10** — 추론 지원
- **Hugging Face Transformers** — 언어 모델
- **CUDA 12** — GPU 가속

**워크플로우**:
```
데이터 수집 → LeRobot 포맷 변환 → Octo 파인튜닝 → 추론 (Pi Zero / 서버)
  pi0_data       convert_to_lerobot    Octo_finetune    inference / pi0_inference
```

**주요 파일**:
| 파일 | 역할 |
|:---|:---|
| `VLA.py` | VLAModelWrapper 추상 클래스, ROS2 노드 통합 |
| `Octo_finetune.ipynb` | Octo 모델 파인튜닝 노트북 |
| `collect_pi0_data.py` | Pi Zero 카메라 데이터 수집 |
| `convert_to_lerobot.py` | LeRobot 표준 포맷 변환 |
| `inference.py` | 서버 배치 추론 (gRPC/REST) |
| `pi0_inference.py` | 온디바이스 추론 (양자화) |

**입력 → 출력**: `(이미지, 언어 지시) → 7-DOF 액션 벡터`

</details>

---

## 🖼️ 갤러리

<table>
<tr>
<td width="50%" align="center">
  <img src="포트폴리오이미지/FMS2 (1).png" width="100%"/>
  <br/><b>FMS 대시보드</b>
</td>
<td width="50%" align="center">
  <img src="포트폴리오이미지/웹에서의 다양한 로봇 상태.png" width="100%"/>
  <br/><b>실시간 로봇 상태 모니터링</b>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <img src="포트폴리오이미지/시뮬레이션환경 최적화.png" width="100%"/>
  <br/><b>시뮬레이션 환경 최적화</b>
</td>
<td width="50%" align="center">
  <img src="포트폴리오이미지/그림1.png" width="100%"/>
  <br/><b>시스템 개요</b>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <img src="포트폴리오이미지/로봇 경로 교착 상태 (노란색).png" width="100%"/>
  <br/><b>⚠️ 경로 교착 상태 감지</b>
</td>
<td width="50%" align="center">
  <img src="포트폴리오이미지/로봇 경로 교착상태 해제.png" width="100%"/>
  <br/><b>✅ 교착 상태 자동 해제</b>
</td>
</tr>
</table>

---

## 🛠️ 기술 스택 요약

<table>
<thead>
<tr>
<th>계층</th>
<th>컴포넌트</th>
<th>언어 / 프레임워크</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3"><b>🏢 서버</b></td>
<td>FMS Server</td>
<td>Rust · Tonic · Axum · Tokio · SQLx</td>
</tr>
<tr>
<td>Database</td>
<td>PostgreSQL (pg_notify · LISTEN)</td>
</tr>
<tr>
<td>Web Dashboard</td>
<td>Next.js 14 · TypeScript · Three.js · Tailwind CSS</td>
</tr>
<tr>
<td rowspan="3"><b>🤖 로봇</b></td>
<td>Client Agent</td>
<td>Python · ROS2 Humble · gRPC · Asyncio</td>
</tr>
<tr>
<td>Navigation</td>
<td>Nav2 · AMCL · SLAM Toolbox · DWB</td>
</tr>
<tr>
<td>Task Scripts</td>
<td>Python · OpenCV · NumPy</td>
</tr>
<tr>
<td><b>🎮 시뮬레이션</b></td>
<td>Unity DT</td>
<td>Unity 6 · C# · ROS-TCP-Connector · Articulation Body</td>
</tr>
<tr>
<td rowspan="2"><b>🧠 ML</b></td>
<td>Training</td>
<td>JAX · Flax · TensorFlow 2.15 · Hugging Face</td>
</tr>
<tr>
<td>Models</td>
<td>Octo · OpenVLA · LeRobot</td>
</tr>
<tr>
<td><b>📡 통신</b></td>
<td>Protocols</td>
<td>gRPC (HTTP/2) · WebSocket · REST · ROS2 DDS</td>
</tr>
</tbody>
</table>

---

## 🚀 실행 가이드

### 1. FMS 서버 (Docker Compose)

```bash
cd FMS
docker-compose up
```
- 🦀 **gRPC 서버**: `localhost:8001`
- 🌐 **REST/WS 서버**: `localhost:8080`
- 📊 **웹 대시보드**: `localhost:3000`
- 🐘 **PostgreSQL**: `localhost:5432`

### 2. AMR 자율주행 (WSL2)

```bash
# 멀티 로봇 Nav2 실행 (10대)
cd AMR
bash scripts/run_nav2.sh robot_01 1
```

### 3. Robot 클라이언트 (Python)

```bash
cd giraffe
source .env && source /opt/ros/humble/setup.bash
python3 -m giraffe_robot.main --ros-args -p cart_id:=1

# 또는 N대 병렬 실행
bash scripts/start_robots.sh 10
```

### 4. VLA 추론

```bash
cd VLA_train
pip install -r requirements.txt
python inference.py
```

---

## 👥 Team

<div align="center">

| 김기남 | 김선일 | 김연호 |
|:---:|:---:|:---:|
| 🦀 FMS · 🌐 Web | 🎮 Unity · 🗺️ ROS2 | 🧠 VLA · 🦾 Robot |
| [작업 로그](진행상황/김기남.md) | [작업 로그](진행상황/김선일.md) | [작업 로그](진행상황/김연호.md) |

</div>

---

## 📚 참고 자료

- 📖 [FMS 아키텍처 상세 문서](FMS/Outline.md)
- 🗺️ [경로 탐색 알고리즘](FMS/PATHFINDING.md)
- 🤖 [로봇 경로 계획](FMS/ROBOT_PATH_PLANNING.md)
- 📡 [REST API 명세](FMS/api.md)
- 🎨 [포트폴리오 페이지](portfolio.html)
- 📊 [ROS 그래프 뷰어](graph_viewer.html)

---

<div align="center">

### 🦒 Savanna — Where Robots Roam Free in the Warehouse

*SSAFY 14기 공통 프로젝트 · S14P21A604*

<sub>Built with ❤️ using Rust, ROS2, Unity 6, Next.js, and JAX</sub>

</div>
