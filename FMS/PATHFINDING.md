# FMS 경로 계획 (Pathfinding) 구조 정리

## 1. 개요

FMS 서버는 각 카트에 미션을 발급할 때, 충돌 없는 이동 경로를 사전에 계산하여 노드 목록으로 전달한다.
단순 최단 경로(A*)가 아니라 **Time-Space A\*** 를 사용하며, 여러 카트가 동시에 이동할 때 서로 같은 지점을 같은 시각에 점유하지 않도록 예약 기반 충돌 회피를 수행한다.

---

## 2. 좌표 체계

### Unity → ROS 변환 공식

```
ros_x = unity_z + 65.3221664
ros_y = -(unity_x + 148.772614)
```

- ROS (0, 0) = Unity (-148.772614, 0.07, -65.3221664)
- 실측 검증 포인트:
  - Unity (30.49, _, -157.24) → ROS (-91.92, -179.26) ✓
  - Unity (-154.92, _, -158.48) → ROS (-93.16, +6.15) ✓

### 3D 시각화(Three.js) 매핑

```
Three.js x = ROS x
Three.js z = ROS y
```

WebSocket으로 수신한 카트 좌표(`x`, `y`)를 그대로 Three.js의 `x`, `z`에 매핑한다.

---

## 3. 웨이포인트 그래프 (`ros_graph.json`)

- **노드 수:** 583개
- **로봇 이동 속도:** `0.8 m/s` (엣지 cost 계산 기준)
- **엣지 cost:** 두 노드 간 유클리드 거리 ÷ 속도, 올림 처리 (최소 1초)
- **방향:** 양방향 (무방향 그래프)
- **빌드 시점:** 서버 시작 시 `include_str!`로 바이너리에 임베드, 런타임에 `WaypointGraph::build()` 호출

```
소스: server/src/planner/graph.rs
데이터: server/data/ros_graph.json
```

### nearest_node

실제 좌표(ROS x, y)에서 그래프 노드로 snap할 때 유클리드 최근접 노드를 사용한다.
경로 시작/도착점, 체류(dwell) 예약 모두 이 방식으로 노드를 찾는다.

---

## 4. Time-Space A\* 탐색

```
소스: server/src/planner/time_astar.rs
```

### 기본 개념

일반 A\*의 상태가 `(노드)`라면, Time-Space A\*의 상태는 `(노드, 타임스텝)` 쌍이다.
같은 노드라도 도착 시각이 다르면 서로 다른 상태로 취급한다.

### 탐색 파라미터

| 파라미터 | 값 | 설명 |
|---|---|---|
| `WAIT_COST` | 1초 | 대기 1회당 비용 |
| `MAX_TIMESTEP` | **10,000초** | 출발 타임스텝 기준 최대 탐색 범위 |

> **MAX_TIMESTEP 변경 이력:** 초기값 3,000 → 10,000으로 상향
> DROPOFF 등 병목 구역에서 다수 카트 예약이 겹칠 때 3,000초 내 빈 슬롯을 찾지 못해 경로 탐색이 간헐적으로 실패하는 문제가 있었다. 10,000으로 확장하여 혼잡 시에도 더 먼 미래 타임슬롯까지 탐색 가능하게 수정.

### 탐색 동작

```
상태: (노드 ID, 타임스텝)
초기: (start_node, t_start)
목표: (goal_node, 임의 t)

확장 시 두 가지 액션:
  1. 이동: 인접 노드로 이동 (cost = 엣지 이동 시간)
  2. 대기: 같은 노드에서 1초 대기 (cost = 1)

충돌 체크 (ReservationTable):
  - 목적지 노드의 도착 타임스텝이 다른 카트에게 예약되어 있으면 해당 엣지 스킵
  - 이동 중간 타임스텝도 출발 노드 기준으로 체크
```

### 휴리스틱

출발-목적지 노드 간 유클리드 거리를 속도(`0.8 m/s`)로 나눈 값 (admissible, 낙관적 추정).

---

## 5. 예약 테이블 (`ReservationTable`)

```
소스: server/src/planner/reservation.rs
```

```
자료구조:
  entries:  HashMap<(node_id, timestep), cart_id>
  by_cart:  HashMap<cart_id, HashSet<(node_id, timestep)>>
```

| 동작 | 설명 |
|---|---|
| `reserve(cart_id, path)` | A\* 결과 경로의 모든 (노드, 타임스텝)을 해당 카트 명의로 등록 |
| `is_available(node, t)` | 해당 (노드, 타임스텝)이 비어있는지 확인 — A\* 탐색 중 호출 |
| `release(cart_id)` | 미션 완료·취소 시 해당 카트의 전체 예약 해제 |
| `cleanup(current_time)` | 과거 타임스텝 엔트리 제거 (주기적 호출, 메모리 누수 방지) |

---

## 6. 체류(Dwell) 예약

이동 경로 외에, 작업 위치(피킹/드롭오프/충전)에서 정지하는 시간도 예약 테이블에 등록한다.

```
소스: server/src/planner/dwell.rs
```

| 체류 종류 | 시간 |
|---|---|
| 피킹 1층 (1개 기준) | 35초 |
| 피킹 2층 | 39초 |
| 피킹 3층 | 43초 |
| 피킹 4층 | 47초 |
| 피킹 5층 | 51초 |
| 추가 물체 1개당 | +10초 |
| 드롭오프(반출) | 5초 |
| 충전 도킹 정렬 | 3초 |
| 에러 대기 (휴먼 개입) | 60초 |

---

## 7. 미션 빌드 흐름

```
소스: server/src/sender/mission/builder.rs
```

하나의 주문에 대해 다음 순서로 경로를 이어붙인다:

```
카트 현재 위치
  │
  ├─ [plan_route] → PICKUP 위치 (× 주문 라인 수)
  │     └─ reserve_dwell: 피킹 체류
  │
  ├─ [plan_route] → DROPOFF 위치
  │     └─ reserve_dwell: 드롭오프 체류 (5초)
  │
  ├─ [plan_route] → END_WAY_POINT
  │
  └─ [plan_route] → 충전 구역 (home_zone)
        └─ reserve_dwell: 도킹 체류 (3초)
```

각 구간마다 `plan_route`가 실패하면 미션 전체를 생성하지 않는다 (`None` 반환).

### node_id 생성 규칙

```
이동 노드:  {mission_id}_move_{segment_idx}_{i}
피킹 노드:  {mission_id}_pick_{index}
드롭오프:   {mission_id}_dropoff
충전:       {mission_id}_charge
종료 지점:  {mission_id}_end_way
```

mission_id 접두사를 붙여 `mission_nodes` 테이블의 PK 충돌을 방지한다.

---

## 8. 알려진 한계

| 항목 | 내용 |
|---|---|
| DROPOFF 병목 | 모든 카트가 단일 DROPOFF 구역을 공유하므로 동시 다수 카트 이탈 시 예약 혼잡 발생 가능. MAX_TIMESTEP 10,000으로 완화. |
| 경로 재계획 없음 | 미션 발급 후 실제 주행 중 경로 변경은 로봇 자체 회피에 의존. FMS 레벨 재계획(replan) 함수는 구현되어 있으나 현재 미사용. |
| 그래프 정적 | 장애물 변화, 선반 재배치 등 동적 환경 변화를 그래프에 반영하려면 서버 재빌드 필요 (`include_str!` 컴파일 타임 임베드). |
