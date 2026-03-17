# EXSAVER 2.0 Edge Gateway (CMG) 연동 규격서

**문서 버전**: v1.0.0-draft.6<br>
**작성일**: 2026-03-17<br>
**대상**: EXSAVER 2.0 플랫폼 서버 ↔ CMG(현장 엣지 게이트웨이) 연동 개발자

## 문서 변경 이력 (Revision History)

| 버전           | 변경 일자  | 변경 내역                                                                                                                                                                                                                                                                                                                                                                                                                                        | 작성자 |
| :------------- | :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----- |
| v1.0.0-draft.1 | 2026-02-27 | - 연동 규격서 초안 작성<br>- MQTT 통신 규격 및 제어/수집 페이로드 구조 정의                                                                                                                                                                                                                                                                                                                                                                      | -      |
| v1.0.0-draft.2 | 2026-03-06 | - [수정] 6항. 장애 대응 및 누적 데이터 무결성 보장 정책 전면 재작성 (오프셋 보정 아키텍처 반영)<br>- [추가] 7항. 데이터 흐름 및 저장 관점의 취약점과 한계 신설                                                                                                                                                                                                                                                                                   | -      |
| v1.0.0-draft.3 | 2026-03-06 | - [추가] 4.1.1항. 과거 데이터 일괄 전송(Bulk) 페이로드 규격 및 트래픽 제어 정책 신설                                                                                                                                                                                                                                                                                                                                                             | -      |
| v1.0.0-draft.4 | 2026-03-12 | - **[정책 변경] 'Zero-Bulk(과거 데이터 일괄 전송 폐지)' 전략 도입**<br>- [변경] 기존 `bulk` 관련 조항은 당분간 히스토리 비교를 위해 취소선 처리하여 유지<br>- [수정] 6.1항 및 6.2항 상위 통신 장애 시 복구 시나리오 변경 (최신값 1건 전송)                                                                                                                                                                                                       | -      |
| v1.0.0-draft.5 | 2026-03-17 | - [규격 보완] 비동기 환경의 `cmd_id` 목적(트랜잭션 식별) 및 중복 수신(Idempotency) 방어 규칙 명시<br>- [규격 보완] `RELAY_CONTROL` 제어 성공 응답(ACK)에 실제 변경된 릴레이 상태값 포함 규칙 신설                                                                                                                                                                                                                                                | -      |
| v1.0.0-draft.6 | 2026-03-17 | - **[구조 개편]** 4.1~4.3항 제목 계층(Hierarchy) 통일<br>- **[기능 추가]** `POLL_ALL_DATA` (전체 즉시 데이터 수집) 명령어 추가<br>- **[규격 최적화] 펌웨어 개발 환경(C/C++) 최적화를 위한 5대 체크포인트 반영**<br> 1) QoS 정책 명시<br> 2) 배열 및 문자열 최대 크기(Max Size) 제한 명시<br> 3) 부분 성공(Partial Success) 응답 정책 추가<br> 4) **`ts` 타임스탬프 규격을 ISO 8601에서 Unix Epoch Time(`time_t`, 초 단위 정수형)으로 전면 교체** | -      |

<br>

> ⚠️ **주의 및 일러두기**<br>
> 본 문서(Draft)에는 연동 하드웨어 개발 파트너사와 **아직 최종 협의되지 않은 기능 및 통신 스펙이 일부 포함**되어 있습니다. 해당 내용들은 추후 기술 미팅 및 펌웨어 구현 가능 여부 검토에 따라 변경될 수 있습니다.

<br><br>

---

## 1. 시스템 아키텍처 및 역할 정의

본 시스템은 중앙 서버와 현장의 CMG 간 MQTT 프로토콜을 사용하여 비동기 통신을 수행합니다. CMG는 하위 LCU/RTU와 전력선 통신(PLC)을 수행하며, 서버와 현장 장비 간의 제어 및 데이터를 중계하는 미들웨어 역할을 담당합니다.

```mermaid
graph LR
    A[EXSAVER Server] <-->|MQTT / TCP| B(Mosquitto Broker)
    B <-->|MQTT / TCP| C{CMG Gateway}
    C <-->|PLC 220V| E[LCU 4/6 Channel]
    C <-->|PLC 220V| F[RTU Touch Panel]

    style A fill:#0052cc,stroke:#fff,stroke-width:2px,color:#fff
    style B fill:#e67e22,stroke:#fff,stroke-width:2px,color:#fff
    style C fill:#27ae60,stroke:#fff,stroke-width:2px,color:#fff
```

<br><br><br><br>

---

## 2. MQTT 통신 기본 규약

### 2.1. 브로커 접속 정보

- **Host**: `mqtt.exsaver.net` (예정, 임시 IP 별도 제공)
- **Port**: `1883` (TCP) / `8883` (TLS)
- **Protocol**: MQTT v3.1.1 또는 v5.0
- **Client ID**: `cmg_{12자리소문자MAC}` (예: `cmg_001122334401`)

<br>

### 2.2. 기기 식별자 (ID) 규칙

- 모든 기기의 ID는 콜론(`:`)을 제외한 **12자리 소문자 MAC 주소**를 기반으로 합니다.
- **CMG ID 예시**: `cmg_001a2b3c4d5e`
- **LCU ID 예시**: `lcu_001a2b3c4d5e`
- **RTU ID 예시**: `rtu_001a2b3c4d5e`

<br>

### 2.3. 토픽(Topic) 구조 (Flattening 적용)

물리적 위치 이동에 따른 하위 통신 토픽 수정 작업을 방지하기 위해, 건물이나 층수 같은 위치 정보를 배제한 **'평탄화(Flattened)'** 토픽 구조를 사용합니다. 모든 통신은 `exsaver/cmg/{cmg_id}/...` 형태로 이루어지며, 목적에 따라 아래와 같이 세분화됩니다.

**① CMG 상태 보고 (Status & LWT)**

- **토픽**: `exsaver/cmg/{cmg_id}/status`
- **용도**: CMG가 브로커에 접속했을 때의 연결 알림(Birth) 및 비정상 종료 시 시스템에서 발행하는 연결 종료(LWT) 메시지용.

**② LCU 전력 데이터 수집 (Telemetry)**

- **토픽**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/data`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/lcu/lcu_001122334402/data`
- **용도**: 하위 LCU들이 1분 주기로 측정하는 전력 데이터(약어 JSON)를 서버로 전송할 때 사용.

**③ 서버 ➔ CMG 제어 명령 수신 (Command)**

- **토픽**: `exsaver/cmg/{cmg_id}/cmd`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/cmd`
- **용도**: 서버가 CMG에 릴레이 제어, 기기 프로비저닝, 네트워크 복구(RESTORE) 등의 명령을 전송할 때 사용.

**④ CMG ➔ 서버 명령 수행 결과 보고 (Event)**

- **토픽**: `exsaver/cmg/{cmg_id}/event/{event_type}`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/event/provision`
- **용도**: 수신된 명령의 처리 결과(성공/실패 여부)를 서버로 회신할 때 사용.

### 2.4. QoS (Quality of Service) 정책

통신 신뢰성과 네트워크 대역폭의 균형을 위해 트래픽 특성에 따라 QoS를 분리 적용합니다.

- **QoS 0 (At most once)**: `data` 토픽 적용. (대량의 수집 데이터는 트래픽 최적화를 위해 전송 보장을 생략함)
- **QoS 1 (At least once)**: `cmd`, `event`, `status` 토픽 적용. (제어 명령, 응답, 그리고 연결 상태 보고는 유실 방지를 위해 반드시 1회 이상 수신되어야 함)

<br><br><br><br>

---

## 3. 기기 상태 관리 및 LWT (Last Will and Testament)

네트워크 단절 시 서버가 CMG의 상태를 정확히 인지할 수 있도록, **반드시 LWT를 설정하여 연결(Connect)** 해야 합니다.

```mermaid
stateDiagram-v2
    [*] --> Offline: 전원 인가 / 연결 끊김
    Offline --> Online: MQTT Connect & Birth Message 발행
    Online --> Offline: 통신 장애 발생 (Broker가 LWT 자동 발행)
    Online --> Offline: 정상 종료 (Disconnect 전 Offline 발행)
```

<br>

### 3.1. 연결 유지 (Keep-Alive)

- **주기**: `60초`.

<br>

### 3.2. 상태 보고 토픽 (Birth / LWT)

- **Topic**: `exsaver/cmg/{cmg_id}/status`
- **QoS**: `1`
- **Retain**: `true` (서버가 나중에 접속해도 최종 상태를 확인할 수 있도록 유지)

**Payload (Birth Message - 연결 성공 시 CMG가 발행)**

```json
{
  "status": "online",
  "ts": 1773316800,
  "ip_address": "192.168.1.100"
}
```

**Payload (LWT Message - 연결 시 Broker에 사전 등록)**

```json
{
  "status": "offline",
  "ts": 1773316800
}
```

<br><br><br><br>

---

## 4. 데이터 전송 및 제어 페이로드 규격

본 시스템은 네트워크 대역폭 효율화 및 시스템 안정성 확보를 위해 **하이브리드 페이로드 구조**를 채택합니다.

1. 수집 빈도가 높은 **데이터(Telemetry)**는 데이터 크기 최소화를 위해 **약어(Short Key)**를 사용합니다.
2. 제어 명령(Command) 및 이벤트(Event)는 가독성 및 식별 오류 방지를 위해 **전체 단어(Full Word)**를 사용합니다.

<br>

### 4.1. LCU 전력 데이터 (Telemetry: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/data`
- **구조**: LCU 공통 환경 데이터(전압, 주파수, 온도)와 하위 채널별 데이터 배열(`ch`)을 분리하여 중복 트래픽을 최소화한 구조.

**[데이터 페이로드 예시 (6채널 LCU 기준)]**
_(주의: 물리적 채널 수에 맞추어 `ch` 배열 내에 모든 채널의 객체가 누락 없이 포함되어야 합니다.)_

```json
{
  "ts": 1773306000,
  "v": 220.1,
  "hz": 59.9,
  "pt": 42.5,
  "ch": [
    {
      "n": 1,
      "s": 1,
      "w": 150.5,
      "a": 0.68,
      "pf": 0.95,
      "sw": 0.0,
      "cw": 10500.5,
      "cs": 120.0
    },
    {
      "n": 2,
      "s": 0,
      "w": 0.0,
      "a": 0.0,
      "pf": 0.0,
      "sw": 15.5,
      "cw": 5000.0,
      "cs": 450.5
    },
    {
      "n": 3,
      "s": 1,
      "w": 45.0,
      "a": 0.21,
      "pf": 0.97,
      "sw": 0.0,
      "cw": 2100.0,
      "cs": 10.0
    },
    {
      "n": 4,
      "s": 1,
      "w": 12.3,
      "a": 0.06,
      "pf": 0.88,
      "sw": 0.0,
      "cw": 800.5,
      "cs": 55.2
    },
    {
      "n": 5,
      "s": 0,
      "w": 0.0,
      "a": 0.0,
      "pf": 0.0,
      "sw": 3.2,
      "cw": 150.0,
      "cs": 5.0
    },
    {
      "n": 6,
      "s": 0,
      "w": 0.0,
      "a": 0.0,
      "pf": 0.0,
      "sw": 0.0,
      "cw": 0.0,
      "cs": 0.0
    }
  ]
}
```

**수집 데이터 약어 사전 (Short Key Dictionary)**

**[LCU 공통 데이터]**
| 약어 (Key) | 원본 명칭 (Full Word) | 데이터 타입 | 설명 및 단위 |
| :--- | :--- | :--- | :--- |
| `ts` | timestamp | Integer (`time_t`) | 측정 시간 (Unix Epoch Time, 초 단위 정수형) |
| `v` | voltage_v | Float | LCU 입력단 전압 (V) |
| `hz` | frequency_hz | Float | LCU 입력단 교류 주파수 (Hz) |
| `pt` | pcb_temp_c | Float | LCU 기판 내부 온도 (화재 예방 및 수명 모니터링용, ℃) |
| `ch` | channels | Array | 하위 채널별 개별 전력 데이터 배열 (최대 6개) |

**[채널별 개별 데이터 (`ch` 배열 내부)]**
| 약어 (Key) | 원본 명칭 (Full Word) | 데이터 타입 | 설명 및 단위 |
| :--- | :--- | :--- | :--- |
| `n` | ch_no | Integer | LCU 내 물리적 채널 번호 (4채널: 1-4, 6채널: 1-6) |
| `s` | status | Integer | 릴레이 현재 물리적 상태 (`1` = ON, `0` = OFF) |
| `w` | power_w | Float | 해당 채널의 유효 전력 (W) |
| `a` | current_a | Float | 해당 채널의 전류 (A) |
| `pf` | power_factor | Float | 해당 채널 부하의 역률 (0.0 ~ 1.0) |
| `sw` | saved_w | Float | 현재 차단(OFF) 상태로 인해 실시간 절감 중인 순시 대기전력 (W) |
| `cw` | cumulative_power_wh | Double 또는 Integer | 기기 최초 설치 후 누적 사용 전력량 (Wh) |
| `cs` | cumulative_saved_wh | Double 또는 Integer | 기기 최초 설치 후 누적 절감 전력량 (Wh) |

> ⚠️ **[펌웨어 개발 시 누적 데이터(cw, cs) 타입 유의사항]**
> `cw`와 `cs` 데이터는 누적 값의 크기 증가에 따라 C/C++의 32-bit `float` 자료형 사용 시 정밀도 손실(Precision Loss)로 인한 계측 오류가 발생할 수 있습니다.
> **반드시 64-bit `double` 형을 사용하거나, `uint32_t` (Integer) 자료형을 사용하여 정수형 Wh 단위로 전송**해 주시기 바랍니다.

<br>

> ⚠️ **[폐기됨] 아래 4.1.1 조항은 'Zero-Bulk' 정책 도입으로 삭제되었습니다. (히스토리 파악을 위해 당분간 취소선 유지)**

~~### 4.1.1. 과거 데이터 일괄 전송 (Bulk Telemetry: CMG ➔ Server)~~

~~- **Topic**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/bulk`~~
~~- **목적**: 상위 네트워크 단절 구간 동안 CMG 로컬 스토리지에 임시 버퍼링된 하위 LCU의 과거 계측 데이터를 네트워크 복원 시 서버로 전송합니다.~~

~~**[트래픽 제어 및 분할 전송 정책 (Rate Limiting & Chunking)]**~~
~~1. **초기 지연 분산 (Random Jitter)**: CMG는 상위 네트워크 복구 및 MQTT 접속 직후 즉시 `bulk` 전송을 시작해서는 안 됩니다. 각 기기는 **10초에서 60초 사이의 난수(Random) 대기 시간**을 가진 후 전송을 개시하여 접속 부하를 분산합니다.~~
~~2. **패킷 분할 (Chunking)**: 1회 `bulk` 페이로드 발행 시 포함되는 데이터는 **최대 60건(1시간 분량)**으로 제한합니다.~~
~~3. **전송 속도 제한 (Delay between Publishes)**: 1개의 분할된 `bulk` 메시지를 발행한 후, 다음 `bulk` 메시지를 발행하기 전까지 **최소 500ms(0.5초) 이상의 의도적 지연(Delay)**을 적용해야 합니다.~~
~~4. _(서버 처리 지침)_: 서버 백엔드는 `bulk` 토픽을 실시간 `data` 프로세스와 물리적으로 분리된 비동기 워커(Queue)에서 처리하여 실시간 제어 명령 처리에 지연이 발생하지 않도록 격리(Isolation)해야 합니다.~~

~~**[BULK 데이터 페이로드 규격]**~~
~~기존 `data` 페이로드 객체들을 `records` 배열 내에 포함하고, 배열의 크기를 `count`로 명시하는 래퍼(Wrapper) 구조를 사용합니다.~~

```json
// [폐기됨] BULK 페이로드 예시
// {
//   "count": 2,
//   "records": [ ...생략... ]
// }
```

<br>

### 4.2. 전체 제어 명령어 및 응답 리스트 (Command & Event)

개발자의 구현 편의를 위해 서버의 요청(Command)과 CMG의 응답(Event)을 세트로 구성하여 명세합니다.

- **명령(Command) 토픽 (Server ➔ CMG)**: `exsaver/cmg/{cmg_id}/cmd`
- **응답(Event/Ack) 토픽 (CMG ➔ Server)**: `exsaver/cmg/{cmg_id}/event/{cmd_type}_ack`

<br>

**[전체 제어 명령어 (Command) 요약표]**
각 명령어의 상세 페이로드 규격은 하단의 개별 카테고리 항목을 참조하시기 바랍니다.

| 카테고리                      | `cmd_type`           | 목적 및 설명                                                  | Target   |
| :---------------------------- | :------------------- | :------------------------------------------------------------ | :------- |
| **1. 제어 및 모니터링**       | `RELAY_CONTROL`      | 특정 LCU의 단일/복수 릴레이 채널 전원 ON/OFF 제어             | LCU      |
|                               | `POLL_DATA`          | 1분 주기 보고를 대기하지 않고 즉시 최신 전력 데이터 수집 요청 | LCU      |
|                               | `POLL_ALL_DATA`      | CMG 산하의 모든 LCU 최신 전력 데이터 즉시 일괄 수집 요청      | CMG      |
| **2. 네트워크 및 프로비저닝** | `PROVISION`          | 미할당 기기(LCU/RTU)에 NMK를 주입하여 사설 망(AVLN) 결속      | LCU, RTU |
|                               | `UNPROVISION`        | 기기 망 이탈 및 공장초기화(NMK 초기화) 상태 전환              | LCU, RTU |
|                               | `RESTORE_NETWORK`    | 교체된 신규 CMG에 기존 통신망 암호(NMK) 주입                  | CMG      |
|                               | `GET_NETWORK_INFO`   | CMG 산하 사설망(NMK)에 정상 연결된 하위 기기 리스트 조회      | CMG      |
|                               | `SCAN_UNPROVISIONED` | 현재 공용망(Public Network)에 대기 중인 미등록 기기 목록 스캔 | CMG      |
| **3. 환경 설정 및 정책**      | `SYNC_TIME`          | 장비 내장 RTC 시간 동기화 (오프라인 스케줄 작동용)            | ALL      |
|                               | `SET_STANDBY_CFG`    | 대기전력 차단 설정 (기준 전력 W, 대기 시간 지정)              | LCU      |
|                               | `GET_STANDBY_CFG`    | 현재 기기에 적용된 대기전력 설정값 조회                       | LCU      |
|                               | `SET_SCHEDULE`       | 현장 오프라인 스케줄 데이터 설정                              | CMG      |
|                               | `GET_SCHEDULE`       | 현재 CMG에 저장된 스케줄 리스트 조회                          | CMG      |
| **4. RTU 전용 제어**          | `SET_RTU_TARGET_LCU` | RTU 관할 하위 LCU MAC 리스트 할당                             | RTU      |
|                               | `GET_RTU_TARGET_LCU` | 현재 RTU에 할당된 관할 LCU 리스트 조회                        | RTU      |
|                               | `SET_RTU_GROUPS`     | 채널 단위 논리적 제어 그룹 생성 및 매핑 설정                  | RTU      |
|                               | `GET_RTU_GROUPS`     | 현재 RTU에 설정된 그룹 번호별 타겟 리스트 조회                | RTU      |
|                               | `SET_RTU_MAP_LAYOUT` | RTU 배경 도면 이미지 URL 및 구역(터치 영역) 매핑 설정         | RTU      |
|                               | `GET_RTU_MAP_LAYOUT` | RTU 현재 도면 화면 및 구역 설정 상태 조회                     | RTU      |
| **5. 시스템 유지보수**        | `GET_DEVICE_INFO`    | 펌웨어 버전, 하드웨어 리비전, Uptime, IP 주소 조회            | ALL      |
|                               | `REBOOT`             | 장비 원격 강제 재부팅                                         | ALL      |
|                               | `FIRMWARE_UPDATE`    | 펌웨어 업데이트 수행 명령 (URL 포함)                          | ALL      |

**[응답 정책 및 cmd_id 처리 규칙]**

1. **트랜잭션 식별자 (Transaction ID)**: MQTT는 비동기 프로토콜이므로, 서버가 발행한 요청(Command)과 CMG가 회신하는 결과(Event)의 짝을 맞추기 위해 `cmd_id`를 사용합니다. 이는 특정 `cmd_type`과 세트로 묶이는 값이 아니며, 단순 순차 번호(Sequence Number)도 아닌 서버가 매번 새롭게 발행하는 고유 식별자입니다. **(최대 64 Byte 문자열)**
2. **Echo-back 원칙**: CMG는 `cmd_id`의 내부 포맷을 해석하거나 검증할 필요가 없습니다. 수신한 `cmd_id` 값을 메모리에 임시 보관했다가, 응답(ACK) 메시지를 발행할 때 원본 그대로(Bypass) 포함하여 회신하기만 하면 됩니다.
3. **비동기 순서 및 중복 수신 방어 (Idempotency)**: 여러 명령이 동시에 수신될 경우 처리 완료 순서대로 독립적으로 응답하면 되며, 순서를 강제할 필요가 없습니다. 단, 네트워크 불안정으로 인해 **이미 처리된 동일한 `cmd_id`가 중복 수신될 경우**, CMG는 하드웨어 중복 제어를 생략하고 기존 처리 결과(성공 ACK)만 재발송해야 합니다.

**[상태 코드 (status) 정의]**
| `status` 값 | 의미 및 조건 |
| :--- | :--- |
| `COMPLETED` | 명령 정상 수행. **(부분 성공 포함)** 제어 결과 또는 조회(GET) 시 `data` 객체 포함. |
| `FAILED` | 통신 불가, 파라미터 오류 등 수행 실패. (`error_code` 및 `message` 필수) |
| `IN_PROGRESS`| `FIRMWARE_UPDATE`, `SCAN_UNPROVISIONED` 등 완료까지 장시간이 소요되는 작업의 진행 상태.<br><br>**[장기 작업 처리 가이드]** CMG는 명령 수신 직후 즉시 동일한 `cmd_id`와 함께 `IN_PROGRESS`를 1차 응답하여 서버의 타임아웃을 방지해야 합니다. 이후 실제 작업이 최종 완료되면 다시 동일한 `cmd_id`로 `COMPLETED` (또는 `FAILED`) 응답을 2차 전송해야 합니다. |

**[공통 실패 응답 (FAILED) 페이로드 규격]**
명령 수행 완전 실패 시 아래 포맷으로 회신하며, 하단 개별 명령어 명세에서는 편의상 실패 예시를 생략합니다.

```json
{
  "cmd_id": "req-xxxx",
  "target_id": "lcu_001122334402",
  "status": "FAILED",
  "message": "Error description here",
  "error_code": "ERR_SPECIFIC_CODE"
}
```

---

#### 카테고리 1: 제어 및 모니터링 (Control & Monitor)

##### 1) RELAY_CONTROL (릴레이 제어)

특정 LCU의 단일/복수 릴레이 채널 전원을 제어합니다. (채널 배열 최대 6개)

- **부분 성공(Partial Success) 규칙**: 4개 채널 제어 중 일부만 성공하더라도 `status`는 `COMPLETED`로 응답하되, 실제 하드웨어에 반영 확정된 물리적 릴레이 상태만을 `data` 객체 배열에 정확히 담아 반환해야 합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-1001",
  "cmd_type": "RELAY_CONTROL",
  "target_id": "lcu_001122334402",
  "channels": [
    { "ch_no": 1, "action": "OFF" },
    { "ch_no": 2, "action": "OFF" }
  ]
}

// [응답] CMG ➔ Server (Topic: .../event/relay_control_ack)
{
  "cmd_id": "req-1001",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "data": {
    "channels": [
      { "ch_no": 1, "status": "OFF" },
      { "ch_no": 2, "status": "ON" } // 예: 2번 채널 융착 결함으로 OFF 제어 실패 (부분 성공)
    ]
  },
  "message": "Success"
}
```

##### 2) POLL_DATA (특정 기기 즉시 데이터 수집)

1분 주기 보고를 대기하지 않고 즉시 최신 전력 데이터를 수집합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-1002",
  "cmd_type": "POLL_DATA",
  "target_id": "lcu_001122334402"
}

// [응답] CMG ➔ Server (Topic: .../event/poll_data_ack)
// (주의: 계측 데이터 자체는 이 응답에 포함하지 않으며, 이 응답 직후 `data` 토픽으로 해당 기기의 계측 데이터를 강제 발행합니다.)
{
  "cmd_id": "req-1002",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "message": "Telemetry data will be published immediately via data topic"
}
```

##### 3) POLL_ALL_DATA (전체 즉시 데이터 수집)

CMG 관할 하에 있는 모든 LCU의 최신 전력 데이터를 즉시 수집합니다. 서버 초기화 및 대시보드 일괄 동기화에 사용됩니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-1003",
  "cmd_type": "POLL_ALL_DATA",
  "target_id": "cmg_001122334401"
}

// [응답] CMG ➔ Server (Topic: .../event/poll_all_data_ack)
// (주의: CMG는 응답 전송 후, 브로커 및 PLC 망의 과부하(Burst)를 방지하기 위해 각 LCU의 최신 캐시 데이터를 약간의 지연(예: 10~50ms)을 두고 순차적으로 `data` 토픽으로 발행해야 합니다.)
{
  "cmd_id": "req-1003",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "message": "All LCU telemetry data will be published sequentially"
}
```

---

#### 카테고리 2: 네트워크 및 장비 프로비저닝 (Network & Provision)

##### 1) PROVISION (기기 프로비저닝)

미할당 기기(LCU/RTU)에 NMK를 주입하여 사설 망(AVLN)에 결속시킵니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "prov-001",
  "cmd_type": "PROVISION",
  "target_id": "lcu_001122334455",
  "dak_key": "1234567890abcdef",
  "nmk_key": "Arsenal2026"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "prov-001",
  "target_id": "lcu_001122334455",
  "status": "COMPLETED",
  "message": "Provisioning successful"
}
```

##### 2) UNPROVISION (기기 초기화)

기기를 망에서 이탈시키고 공장초기화(NMK 초기화) 상태로 전환합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-2010",
  "cmd_type": "UNPROVISION",
  "target_id": "lcu_001122334455"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-2010",
  "target_id": "lcu_001122334455",
  "status": "COMPLETED",
  "message": "Device unprovisioned"
}
```

##### 3) RESTORE_NETWORK (망 복구)

교체된 신규 CMG에 기존 통신망 암호(NMK)를 주입하여 하위 기기 제어를 복구합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "restore-001",
  "cmd_type": "RESTORE_NETWORK",
  "target_id": "cmg_001122334401",
  "nmk_key": "Arsenal2026",
  "child_ids": [
    "lcu_001122334402",
    "lcu_001122334403"
  ]
}

// [응답] CMG ➔ Server
{
  "cmd_id": "restore-001",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "message": "Network restored"
}
```

##### 4) GET_NETWORK_INFO (네트워크 정보 조회)

CMG 산하 사설망(NMK)에 정상 연결된 하위 기기 리스트를 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-2001",
  "cmd_type": "GET_NETWORK_INFO",
  "target_id": "cmg_001122334401"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-2001",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "data": {
    "connected_devices": [
      "lcu_001122334402",
      "rtu_001122334405"
    ]
  },
  "message": "Success"
}
```

##### 5) SCAN_UNPROVISIONED (미등록 기기 스캔)

현재 공용망(Public Network)에 대기 중인 미등록 기기 목록을 스캔합니다. (장기 소요 작업)

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-2002",
  "cmd_type": "SCAN_UNPROVISIONED",
  "target_id": "cmg_001122334401"
}

// [최종 응답] CMG ➔ Server
{
  "cmd_id": "req-2002",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "data": {
    "unprovisioned_devices": [
      { "mac": "00:11:22:33:44:aa", "device_type": "LCU", "rssi": -45 },
      { "mac": "00:11:22:33:44:bb", "device_type": "RTU", "rssi": -60 }
    ]
  }
}
```

---

#### 카테고리 3: 환경 설정 및 정책 (Config & Policy)

##### 1) SYNC_TIME (시간 동기화)

장비 내장 RTC 시간을 서버 시간으로 동기화합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3002",
  "cmd_type": "SYNC_TIME",
  "target_id": "cmg_001122334401",
  "timestamp": 1773336600
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-3002",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "message": "Time synchronized"
}
```

##### 2) SET_STANDBY_CFG (대기전력 설정)

LCU의 대기전력 차단 기준값을 설정합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3001",
  "cmd_type": "SET_STANDBY_CFG",
  "target_id": "lcu_001122334402",
  "channels": [
    { "ch_no": 1, "is_enabled": true, "threshold_w": 5.0, "delay_sec": 300 },
    { "ch_no": 2, "is_enabled": true, "threshold_w": 3.5, "delay_sec": 600 }
  ]
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-3001",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "message": "Standby configuration applied"
}
```

##### 3) GET_STANDBY_CFG (대기전력 설정 조회)

현재 기기에 적용된 대기전력 설정값을 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3011",
  "cmd_type": "GET_STANDBY_CFG",
  "target_id": "lcu_001122334402"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-3011",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "data": {
    "channels": [
      { "ch_no": 1, "is_enabled": true, "threshold_w": 5.0, "delay_sec": 300 },
      { "ch_no": 2, "is_enabled": true, "threshold_w": 3.5, "delay_sec": 600 }
    ]
  },
  "message": "Success"
}
```

##### 4) SET_SCHEDULE (오프라인 스케줄 설정)

현장 오프라인 스케줄 데이터를 CMG에 저장합니다. (`schedules` 배열 최대 20개 허용)

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3003",
  "cmd_type": "SET_SCHEDULE",
  "target_id": "cmg_001122334401",
  "schedules": [
    {
      "schedule_id": "sch-001",
      "time": "18:00",
      "days": ["MON", "TUE", "WED", "THU", "FRI"],
      "actions": [
        { "lcu_id": "lcu_001122334402", "ch_no": 1, "action": "OFF" }
      ]
    }
  ]
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-3003",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "message": "Schedules successfully saved"
}
```

##### 5) GET_SCHEDULE (오프라인 스케줄 조회)

현재 CMG에 저장된 스케줄 리스트를 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3013",
  "cmd_type": "GET_SCHEDULE",
  "target_id": "cmg_001122334401"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-3013",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "data": {
    "schedules": [
      {
        "schedule_id": "sch-001",
        "time": "18:00",
        "days": ["MON", "TUE", "WED", "THU", "FRI"],
        "actions": [
          { "lcu_id": "lcu_001122334402", "ch_no": 1, "action": "OFF" }
        ]
      }
    ]
  },
  "message": "Success"
}
```

---

#### 카테고리 4: RTU 전용 제어 (RTU Specific)

##### 1) SET_RTU_TARGET_LCU (하위 LCU 할당)

RTU 관할 하위 LCU MAC 리스트를 할당합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4001",
  "cmd_type": "SET_RTU_TARGET_LCU",
  "target_id": "rtu_001122334405",
  "lcu_ids": [
    "lcu_001122334402",
    "lcu_001122334403"
  ]
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-4001",
  "target_id": "rtu_001122334405",
  "status": "COMPLETED",
  "message": "Target LCU list applied"
}
```

##### 2) GET_RTU_TARGET_LCU (하위 LCU 조회)

현재 RTU에 할당된 관할 LCU 리스트를 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4011",
  "cmd_type": "GET_RTU_TARGET_LCU",
  "target_id": "rtu_001122334405"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-4011",
  "target_id": "rtu_001122334405",
  "status": "COMPLETED",
  "data": {
    "lcu_ids": [
      "lcu_001122334402",
      "lcu_001122334403"
    ]
  },
  "message": "Success"
}
```

##### 3) SET_RTU_GROUPS (채널 논리 그룹 매핑)

채널 단위 논리적 제어 그룹 생성 및 매핑을 설정합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4002",
  "cmd_type": "SET_RTU_GROUPS",
  "target_id": "rtu_001122334405",
  "groups": [
    {
      "group_no": 1,
      "group_name": "Zone A",
      "targets": [
        { "lcu_id": "lcu_001122334402", "ch_no": 1 }
      ]
    }
  ]
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-4002",
  "target_id": "rtu_001122334405",
  "status": "COMPLETED",
  "message": "Group settings applied"
}
```

##### 4) GET_RTU_GROUPS (그룹 조회)

현재 RTU에 설정된 그룹 번호별 타겟 리스트를 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4012",
  "cmd_type": "GET_RTU_GROUPS",
  "target_id": "rtu_001122334405"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-4012",
  "target_id": "rtu_001122334405",
  "status": "COMPLETED",
  "data": {
    "groups": [
      {
        "group_no": 1,
        "group_name": "Zone A",
        "targets": [
          { "lcu_id": "lcu_001122334402", "ch_no": 1 }
        ]
      }
    ]
  },
  "message": "Success"
}
```

##### 5) SET_RTU_MAP_LAYOUT (도면 및 터치 구역 설정)

RTU 배경 도면 이미지 URL 및 구역(터치 영역) 매핑을 설정합니다. (`touch_zones` 배열 최대 10개 허용)

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4003",
  "cmd_type": "SET_RTU_MAP_LAYOUT",
  "target_id": "rtu_001122334405",
  "bg_image_url": "[http://exsaver.net/assets/bg/floor2.png](http://exsaver.net/assets/bg/floor2.png)",
  "touch_zones": [
    {
      "zone_id": "zone-01",
      "group_no": 1,
      "rect": { "x": 100, "y": 250, "w": 300, "h": 200 }
    }
  ]
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-4003",
  "target_id": "rtu_001122334405",
  "status": "COMPLETED",
  "message": "Map layout applied"
}
```

##### 6) GET_RTU_MAP_LAYOUT (도면 설정 조회)

RTU 현재 도면 화면 및 구역 설정 상태를 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4013",
  "cmd_type": "GET_RTU_MAP_LAYOUT",
  "target_id": "rtu_001122334405"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-4013",
  "target_id": "rtu_001122334405",
  "status": "COMPLETED",
  "data": {
    "bg_image_url": "[http://exsaver.net/assets/bg/floor2.png](http://exsaver.net/assets/bg/floor2.png)",
    "touch_zones": [
      {
        "zone_id": "zone-01",
        "group_no": 1,
        "rect": { "x": 100, "y": 250, "w": 300, "h": 200 }
      }
    ]
  },
  "message": "Success"
}
```

---

#### 카테고리 5: 시스템 유지보수 (System & Maintenance)

##### 1) GET_DEVICE_INFO (장비 정보 조회)

펌웨어 버전, 하드웨어 리비전, Uptime, IP 주소를 조회합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-5001",
  "cmd_type": "GET_DEVICE_INFO",
  "target_id": "lcu_001122334402"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-5001",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "data": {
    "fw_version": "v1.2.4",
    "hw_revision": "rev.B",
    "uptime_sec": 86400,
    "plc_mac": "00:11:22:33:44:02"
  },
  "message": "Success"
}
```

##### 2) REBOOT (원격 강제 재부팅)

장비를 원격으로 강제 재부팅합니다. (반드시 응답 메시지를 우선 발행한 후 펌웨어 제어 로직을 수행합니다.)

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-5002",
  "cmd_type": "REBOOT",
  "target_id": "cmg_001122334401"
}

// [응답] CMG ➔ Server
{
  "cmd_id": "req-5002",
  "target_id": "cmg_001122334401",
  "status": "COMPLETED",
  "message": "Rebooting system..."
}
```

##### 3) FIRMWARE_UPDATE (펌웨어 업데이트)

장기 소요 작업에 대한 IN_PROGRESS 1차 응답 및 COMPLETED 2차 응답의 예시입니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-5003",
  "cmd_type": "FIRMWARE_UPDATE",
  "target_id": "lcu_001122334402",
  "download_url": "[http://exsaver.net/firmware/lcu_v1.3.0.bin](http://exsaver.net/firmware/lcu_v1.3.0.bin)",
  "target_version": "v1.3.0",
  "checksum": "a1b2c3d4e5f6e7f8..."
}

// [1차 응답 - 수신 직후 발행] CMG ➔ Server
{
  "cmd_id": "req-5003",
  "target_id": "lcu_001122334402",
  "status": "IN_PROGRESS",
  "data": {
    "progress_percent": 0
  },
  "message": "Downloading firmware..."
}

// [2차 최종 응답 - 작업 완료 후 발행] CMG ➔ Server
{
  "cmd_id": "req-5003",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "message": "Firmware update successful"
}
```

<br>

### 4.3. 자발적 상태 변화 이벤트 보고 (Autonomous Event: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/event/state_change`
- **목적**: 기기 로컬의 자발적인 릴레이 상태 변경 발생 시, 주기적 보고(`data`)를 대기하지 않고 즉시 변경 상태를 전송하여 상위 시스템의 동기화를 수행합니다.
- **발생 조건**:
  1. RTU 로컬 조작을 통한 제어.
  2. CMG 내장 스케줄(타이머)에 의한 자동 제어.
  3. LCU 대기전력 차단 기능 작동.
  4. 재부팅 등 기기 자체 초기화에 의한 릴레이 상태 변경.

**[상태 변화 이벤트 페이로드 규격]**

```json
{
  "event_type": "STATE_CHANGE",
  "target_id": "lcu_001122334402",
  "trigger_type": "REBOOT",
  "trigger_id": "power_cycle",
  "channels": [
    { "ch_no": 1, "action": "OFF" },
    { "ch_no": 2, "action": "OFF" }
  ],
  "ts": 1773331500
}
```

**[trigger_type (발생 원인) 정의]**
| `trigger_type` | 설명 및 `trigger_id` 매칭 |
| :--- | :--- |
| `RTU` | 스위치 물리적 조작 (`trigger_id`에 RTU ID 기입) |
| `SCHEDULE` | 스케줄 동작 (`trigger_id`에 스케줄 ID 기입) |
| `STANDBY_CUTOFF` | 대기전력 차단 작동 (`trigger_id`에 "auto" 기입) |
| `MANUAL` | 본체 물리 스위치 강제 조작 |
| `REBOOT` | 재부팅 및 릴레이 초기화 (`trigger_id`에 "power_cycle" 등 기입) |

<br><br><br><br>

---

## 5. 장비 프로비저닝 및 유지보수 시나리오

원활한 시스템 결속 및 장비 교체/장애 시나리오 대응을 위해 다음과 같은 절차를 규정합니다.

<br>

### 5.1. 표준 시운전 (Standard Provisioning)

1. **정보 등록**: 현장 설치 시 기기 바코드(MAC, DAK) 서버 업로드.
2. **도면 매핑**: 서버 UI에서 도면 내 설치 위치와 기기 매핑.
3. **통신 결속**: 서버에서 CMG로 `PROVISION` 명령 전송.

   ```json
   {
     "cmd_id": "prov-001",
     "cmd_type": "PROVISION",
     "target_id": "lcu_001122334455",
     "dak_key": "1234567890abcdef",
     "nmk_key": "Arsenal2026"
   }
   ```

4. **결과**: CMG가 DAK를 이용해 해당 LCU에 NMK를 주입하여 사설망 편입 완료.

<br>

### 5.2. 바코드 누락/접근 불가 시 시운전

**[현장 상황]**: 기기 바코드 정보 미등록 후 마감재로 은폐되어 물리적 확인이 불가한 경우, CMG는 해당 미할당 기기를 공용망(Public Network) 상태로 감지하여 데이터를 수신해야 합니다. 서버는 아래 방식으로 위치를 추적하여 등록합니다.

**① 제어 응답 확인 방식**

- **동작**: 서버가 공용망의 미할당 LCU에 주기적으로 `RELAY_CONTROL` (ON/OFF) 명령을 발송합니다.
- **결과**: 현장 관리자가 물리적 릴레이 작동음을 통해 위치를 식별한 후 시스템에 등록합니다.

**② 부하 변동 확인 방식**

- **동작**: 현장 관리자가 특정 콘센트에 고부하 기기(500W 이상)를 연결 및 작동시킵니다.
- **결과**: 서버는 공용망 수집 데이터 중 `power_w` 값이 해당 부하만큼 급증하는 기기를 식별하여 등록합니다.

<br>

### 5.3. 게이트웨이 기기 교체 (RESTORE_NETWORK)

**[현장 상황]**: 메인 CMG 고장으로 기기를 교체한 상황. 하위 LCU는 이중바닥 아래 설치되어 물리적 접근이 제한됨.
하위 기기의 재시운전 절차를 생략하기 위해, 서버에서 새 CMG에 기존 망 암호를 주입합니다.

1. **망 복구 명령 전송**: 서버가 새 CMG에 `RESTORE_NETWORK` 전송.

   ```json
   {
     "cmd_id": "restore-001",
     "cmd_type": "RESTORE_NETWORK",
     "nmk_key": "Arsenal2026",
     "child_ids": ["lcu_001122334402", "lcu_001122334403"]
   }
   ```

2. **결과**: 수신한 CMG는 NMK를 업데이트하고 사설망에 합류하여 하위 기기 제어를 복원합니다.

<br><br><br><br>

---

## 6. 장애 대응 및 데이터 무결성 보장 정책 (Fault Handling & Data Integrity)

시스템은 통신 장애 및 하드웨어 오류 발생 시 전력량 데이터 유실 및 계측 오류를 방지하기 위해 노드별 역할을 명확히 분리한 **'오프셋(Offset) 보정 기반 아키텍처'**로 구성됩니다.

<br>

### 6.1. 누적 데이터 처리 역할 분담 (Zero-Bulk 전략 도입)

단말(LCU)의 플래시 메모리(eMMC, NAND) 쓰기 수명 한계를 보완하고 무결성을 유지하기 위해 `cw`, `cs` 처리는 아래 원칙을 따릅니다.

1. **LCU (데이터 누산)**: 플래시 메모리에 누적값을 기록하지 않습니다. 휘발성 메모리(RAM)에서만 전력량을 합산하여 CMG로 전송합니다.
2. **CMG (단순 중계 및 상태 유지)**: CMG는 하위 기기의 데이터를 임의 가공하지 않으며, 상위(서버) 통신 단절 시에도 **과거 데이터를 로컬 스토리지에 벌크(Bulk)로 쌓지 않습니다.** 오직 각 기기의 **'가장 최신 수신값 1건'**만 RAM에 유지합니다.
3. **Server (데이터 보정 기준)**: 수신된 기기의 누적값을 원시 카운터(Raw Counter)로 처리하며, 장비 재부팅 또는 교체 시 발생하는 카운터 초기화 현상에 대해 자체 오프셋 보정 로직을 적용하여 최종 전력량을 산출합니다.
   - _산출식_: `최종 전력량 = 기기 수신값(raw_cw) + 서버 내부 보정값(offset)`

<br>

### 6.2. 장애 시나리오별 대응 규격

대표적인 4가지 통신 및 하드웨어 장애 상황에 대한 시스템의 자동 보정 시나리오입니다.

#### 시나리오 1. 하위 구간 통신 단절 (LCU ↔ CMG 간)

- **상황**: LCU와 CMG 간 전력선 통신(PLC)이 일시 단절됨.
- **처리 방식 (LCU RAM 누산)**: 통신 단절 구간에도 LCU 자체 계측 및 RAM 내 누적 연산은 지속됩니다.
- **결과**: 통신 복원 시 누적된 최신 데이터가 전송되므로 총량 데이터의 유실이 방지됩니다.

```mermaid
sequenceDiagram
    autonumber
    participant L as LCU (RAM 누산)
    participant C as CMG (중계)
    participant S as Server (DB)

    note over L,S: [시나리오 1] 하위 통신망(PLC) 장애
    L->>C: 누적 100 Wh 전송
    C->>S: 100 Wh 정상 기록

    note over L,C: ❌ PLC 통신 일시 단절 발생
    note over L: 통신 단절 기간 중에도 자체 계측 지속<br/>(100 ➔ 105 ➔ 110 ➔ 120)
    note over L,C: 🟢 PLC 통신 복구

    L->>C: 복구 시점의 최신 누적값(120 Wh) 전송
    C->>S: 120 Wh 전달
    note over S: 중간 데이터(105, 110) 통신 누락이 있어도<br/>최종 누적 총량(120 Wh)은 오차 없이 보존됨
```

#### 시나리오 2. LCU 정전 및 재부팅

- **상황**: LCU 전원 차단 후 재부팅으로 인하여 RAM 누적 카운터가 0Wh로 초기화됨.
- **처리 방식 (서버 오프셋 보정)**:
  1. 서버는 이전 수신값보다 작은 데이터가 수신될 경우 기기의 리셋 상태를 감지합니다.
  2. 서버 데이터베이스의 `offset` 필드에 직전 수신값을 더하여 보정치를 갱신합니다.
- **결과**: 기기 재시작 이후 전송되는 수신값에 보정치가 합산되므로 누적 데이터의 연속성이 유지됩니다.

```mermaid
sequenceDiagram
    autonumber
    participant L as LCU (RAM)
    participant C as CMG
    participant S as Server (보정 엔진)

    note over L,S: [시나리오 2] 단말 기기 정전/재부팅
    L->>S: raw_cw: 500 전송 (최종: 500)

    note over L: ⚡ LCU 정전 및 재부팅 발생
    note over L: RAM 초기화 됨 (raw_cw = 0)

    L->>C: raw_cw: 0 전송
    C->>S: 0 전달

    note over S: ⚠️ 이전 수신값(500) > 현재 수신값(0)<br/>하락 감지 ➔ "기기 리셋 확정"
    note over S: [오프셋 보정 로직 작동]<br/>새로운 offset = 직전 최종값(500)
    note over S: 최종 전력량 = raw(0) + offset(500) = 500
```

#### 시나리오 3. 하드웨어 전면 교체 (LCU 교체)

- **상황**: LCU 장비가 파손되어 새로운 장비로 교체 진행.
- **처리 방식 (서버 측 기기 매핑 이관)**:
  1. 현장 관리자가 서버 인터페이스에서 기기 교체 등록을 완료합니다.
  2. 서버는 기존 장비의 최종 누적 전력량을 교체된 기기의 초기 `offset` 값으로 이관합니다.
- **결과**: 기기에 누적값을 주입할 필요 없이 서버의 연산만으로 현장 데이터의 연속성을 보장합니다.

```mermaid
sequenceDiagram
    autonumber
    actor A as 현장/시스템 관리자
    participant O as 구형 LCU
    participant N as 신형 LCU
    participant S as Server (DB)

    note over O,S: [시나리오 3] 하드웨어 파손 및 교체
    O->>S: 최종 누적량: 10,000 Wh 기록 후 완전 고장
    note over O,N: 🔧 물리적 기기 철거 및 신형 교체 진행

    A->>S: 서버 UI에서 신형 기기(MAC)로 '장비 교체' 매핑 등록
    note over S: [데이터 이관 로직 작동]<br/>구형 기기의 최종값(10,000)을<br/>신형 기기의 초기 offset으로 자동 부여

    N->>S: 전원 인가 후 통신 시작 (raw_cw: 0 전송)
    note over S: 최종 전력량 = raw(0) + offset(10,000) = 10,000<br/>➔ 연속성 자동 유지 완료
```

#### 시나리오 4. 상위 통신 장애 (CMG ↔ Server 간 인터넷 두절)

> ~~**[기존 정책: CMG 로컬 버퍼링]**~~
> ~~- **상황**: CMG에서 서버 브로커망으로 향하는 외부 네트워크 단절 발생. (하위 통신 정상)~~
> ~~- **처리 방식 (CMG 로컬 버퍼링)**:~~
> ~~1. CMG는 단절을 감지하고 수신된 하위 기기 페이로드를 내부 스토리지에 순차적으로 버퍼링(Buffering)하여 저장합니다.~~
> ~~2. 네트워크 복구 후, 저장된 과거 데이터를 배열 포맷(`bulk` 토픽)으로 일괄 전송합니다.~~
> ~~- **결과**: 서버는 `bulk` 데이터의 생성 시점(`ts`)을 기준으로 데이터베이스에 적재하여 누락된 구간의 데이터를 복원할 수 있습니다.~~

**[변경된 정책: 최신값 복구 로직 - Zero-Bulk]**

- **상황**: CMG에서 서버 브로커망으로 향하는 외부 네트워크 단절 발생. (하위 통신 정상)
- **처리 방식**:
  1. CMG는 외부 네트워크가 단절된 기간 동안 과거 데이터들을 로컬 스토리지에 백업하지 않습니다.
  2. 통신이 복구되면, CMG는 현재 메모리에 유지하고 있는 **각 LCU의 가장 최신 상태 데이터 딱 1건만** `data` 토픽을 통해 서버로 순차 전송합니다.
- **결과**: 서버는 복잡한 과거 데이터 병합(Time Paradox) 로직 없이 즉시 최신 누적량을 정산하며, 시스템 복잡도와 복구 시점의 서버 부하(Thundering Herd)가 원천 차단됩니다.

```mermaid
sequenceDiagram
    autonumber
    participant L as LCU
    participant C as CMG (RAM 버퍼)
    participant S as Server

    note over L,S: [시나리오 4] 상위 통신(인터넷) 두절 및 Zero-Bulk 복구
    C->>S: 실시간 데이터 전송 (정상)

    note over C,S: ❌ 외부 인터넷 통신 두절
    L->>C: 매 1분마다 지속 전송 (101, 102, 103...)

    note over C: ⚠️ Zero-Bulk 정책 적용<br/>로컬 디스크에 과거 데이터를 백업하지 않음.<br/>오직 RAM에 '최신 상태 딱 1건'만 덮어쓰며 유지.

    note over C,S: 🟢 인터넷 통신 복구
    C->>S: 단절 직전 메모리에 쥐고 있던<br/>가장 최신 데이터 딱 1건만 즉시 전송

    note over S: 쏟아지는 Bulk 데이터 처리 대기열 없음!<br/>즉시 최신 누적량으로 최종 정산 (서버 부하 0)
```

<br><br><br><br>

---

## 7. 데이터 흐름 및 저장 관점의 취약점과 한계 (Limitations & Vulnerabilities)

본 시스템은 데이터 보존 및 복구 메커니즘을 포함하나, 하드웨어의 물리적 동작 구조 및 장기 오류 상황에서는 아래와 같은 데이터 유실 취약점이 존재합니다. 본 시스템은 시스템 안정성과 복잡도 감소를 위해 일부 극한 상황에서의 데이터 유실을 아키텍처상 허용(Trade-off)하고 있습니다.

<br>

### 7.1. 래칭 릴레이 지속 구간의 계측 누락 (Blind Spot)

- **현상**: LCU 펌웨어 업데이트 또는 오류에 의한 MCU 재부팅 상황 (약 10~30초 소요).
- **취약점**: 기기 전원 유지를 위해 래칭 릴레이는 기존 상태(ON)를 유지하여 부하 측 전원은 공급되나, 계측 담당 MCU가 정지 상태이므로 해당 시간 동안의 사용 전력은 LCU 내부에서 연산되지 않습니다.
- **한계**: 릴레이 개방 없이 실제 사용된 전력 데이터이나 연산 장치 정지로 인해 유실되는 한계가 있습니다.

<br>

### 7.2. 통신 모듈 파손에 따른 장기 데이터 누락 (Dead Node)

- **현상**: LCU 통신/제어 보드(MCU)가 파손되고 릴레이 접점이 유지된 상태로 고장 발생.
- **취약점**: 장비의 물리적 교체 시점까지 통신 두절(Offline) 상태가 장기간 지속됩니다. 이 기간 동안의 사용 전력은 보정이나 복구가 불가하여 유실됩니다.
- **권장 사항**: 오프라인 상태가 장기화된 기기의 대시보드 표출 시, 과거 평균 사용량 등 추정치(Interpolated Data)를 활용하는 보완 로직을 적용할 수 있습니다.

<br>

> ~~### 7.3. 로컬 스토리지 한계에 따른 과거 데이터 소실 (FIFO 한계)~~ _(Zero-Bulk 정책으로 폐기됨)_
>
> ~~- **현상**: CMG 상위 네트워크의 단절이 물리적 스토리지 한계를 초과하여 지속되는 경우.~~
> ~~- **취약점**: 단절 구간 동안 버퍼링되는 데이터가 스토리지 한계에 도달하면 가장 오래된 데이터부터 순차적으로 삭제(FIFO 방식)하며 덮어쓰기를 수행합니다.~~
> ~~- **한계**: 복구 시점에 잔여 데이터는 전송되나, 용량 초과로 덮어쓰여진 최초 단절 시점의 데이터는 영구 소실됩니다.~~

<br>

### 7.4. CMG 일시적 재부팅 구간의 실시간 차트 누락 (Telemetry Loss)

- **현상**: 시스템 업데이트 또는 오류에 의한 CMG 장비 자체 재부팅 상황.
- **취약점**: 누적 전력량(`cw`, `cs`)은 하위 단말에 보존되어 유실되지 않으나, 1분 주기로 전송되어야 할 실시간 순시 데이터(전력, 전류 등)의 경우 CMG 중계 모듈 부재로 유실됩니다.
- **한계**: 누적 사용량 정산에는 영향이 없으나 대시보드의 실시간 계측 차트에는 선이 끊기는 빈 구간(Gap)이 발생하며 이는 프론트엔드에서 보간(Interpolation)으로 처리됩니다.

<br>

### 7.5. 이중 장애 시 데이터 유실 (Double Fault)

- **현상**: CMG 장비 파손으로 통신 중계가 불가한 상태에서 현장 전원 차단(정전)이 동시 다발적으로 발생.
- **취약점**: CMG는 통신 단절 기간의 과거 데이터를 저장하지 않습니다(Zero-Bulk). 이 기간 중 LCU마저 정전 등으로 재부팅될 경우, RAM 내 누적 데이터(`cw`)가 0으로 초기화되어 단절 구간의 총 누적량은 영구 유실됩니다.
- **한계**: 플래시 메모리 수명 보호(LCU RAM 누산) 및 시스템 복잡도 제거(Zero-Bulk)를 달성하기 위해 BEMS 도메인 관점에서 수용 가능한 리스크(Acceptable Risk)로 합의된 아키텍처적 한계입니다.

```mermaid
sequenceDiagram
    autonumber
    participant L as LCU (RAM)
    participant C as CMG (RAM 버퍼)
    participant S as Server (DB)

    note over L,S: [시나리오 5] 복합 장애 (인터넷 단절 중 LCU 리셋)
    L->>S: 누적 50,000 Wh 전송 (정상 기록됨)

    note over C,S: ❌ 1. 외부 인터넷 통신 두절
    note over L: 자체 누산 지속 (50,000 ➔ 50,200)
    L->>C: 50,200 전송 (CMG는 서버 전송 실패, 메모리 유지)

    note over L: ⚡ 2. LCU 정전/재부팅 발생 (이중 장애)
    note over L: RAM 초기화 (50,200 ➔ 0 증발)
    L->>C: 재부팅 후 새로 누산된 값(10) 전송
    note over C: CMG 메모리의 최신 상태가 10으로 갱신됨

    note over C,S: 🟢 3. 인터넷 통신 복구
    C->>S: 메모리의 최신 데이터 1건(10) 전송

    note over S: ⚠️ 서버의 마지막 기억(50,000) > 현재 수신값(10)<br/>리셋 감지 ➔ offset = 50,000 갱신
    note over S: 최종 전력량 = raw(10) + offset(50,000) = 50,010
    note over L,S: 🚨 결과: 인터넷 단절 중 사용한 200 Wh는 영구 유실됨<br/>(시스템 복잡도를 낮추기 위해 수용된 아키텍처 한계)
```
