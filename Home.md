# EXSAVER 2.0 Edge Gateway (CMG) 연동 규격서

**문서 버전**: v1.0.0 (Draft)
**작성일**: 2026-02-26
**대상**: EXSAVER 2.0 플랫폼 서버 ↔ CMG(현장 엣지 게이트웨이) 연동 개발자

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

---

## 2. MQTT 통신 기본 규약

### 2.1. 브로커 접속 정보

- **Host**: `mqtt.exsaver.net` (예정, 임시 IP 별도 제공)
- **Port**: `1883` (TCP) / `8883` (TLS)
- **Protocol**: MQTT v3.1.1 또는 v5.0
- **Client ID**: `cmg_{12자리소문자MAC}` (예: `cmg_001122334401`)

### 2.2. 기기 식별자 (ID) 규칙

- 모든 기기의 ID는 콜론(`:`)을 제외한 **12자리 소문자 MAC 주소**를 기반으로 합니다.
- **CMG ID 예시**: `cmg_001a2b3c4d5e`
- **LCU ID 예시**: `lcu_001a2b3c4d5e`
- **RTU ID 예시**: `rtu_001a2b3c4d5e`

### 2.3. 토픽(Topic) 구조 (Flattening 적용)

물리적 위치 이동에 따른 하드웨어 펌웨어(토픽) 수정 작업을 원천 차단하기 위해, 건물이나 층수 같은 위치 정보(Site, Building 등)를 배제한 **'평탄화(Flattened)'** 토픽 구조를 사용합니다.
모든 통신은 `exsaver/cmg/{cmg_id}/...` 형태로 이루어지며, 목적에 따라 아래와 같이 세분화됩니다.

**① CMG 상태 보고 (Status & LWT)**

- **토픽**: `exsaver/cmg/{cmg_id}/status`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/status`
- **용도**: CMG가 브로커에 접속했을 때의 탄생 신고(Birth) 및 비정상 종료 시 브로커가 뿌려주는 유언장(LWT) 메시지 발행용.

**② LCU 전력 데이터 수집 (Telemetry)**

- **토픽**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/data`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/lcu/lcu_001122334402/data`
- **용도**: 하위 LCU들이 1분 주기로 측정하는 전력 데이터(약어 JSON)를 서버로 전송할 때 사용.

**③ 서버 ➔ CMG 제어 명령 수신 (Command)**

- **토픽**: `exsaver/cmg/{cmg_id}/cmd`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/cmd`
- **용도**: 서버가 CMG에게 릴레이 차단(제어), 기기 시운전(프로비저닝), 네트워크 복구(RESTORE) 등의 명령을 내릴 때 사용.

**④ CMG ➔ 서버 명령 수행 결과 보고 (Event)**

- **토픽**: `exsaver/cmg/{cmg_id}/event/{event_type}`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/event/provision`
- **용도**: 서버로부터 받은 명령(프로비저닝 등)을 처리한 후, 그 결과(성공/실패 여부)를 서버로 회신할 때 사용.

**⑤ 통신 장애 복구용 과거 데이터 일괄 전송 (Bulk)**

- **토픽**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/bulk`
- **실제 예시**: `exsaver/cmg/cmg_001122334401/lcu/lcu_001122334402/bulk`
- **용도**: 현장 인터넷이 끊겼다가 복구되었을 때, CMG 내부에 저장해 두었던 과거 데이터를 배열 형태로 일괄 전송할 때 사용.

---

## 3. 기기 상태 관리 및 LWT (Last Will and Testament)

네트워크 단절 시 서버가 CMG의 상태를 정확히 인지할 수 있도록, **반드시 LWT를 설정하여 Connect** 해야 합니다.

```mermaid
stateDiagram-v2
    [*] --> Offline: 전원 인가 / 연결 끊김
    Offline --> Online: MQTT Connect & Birth Message 발행
    Online --> Offline: 통신 장애 발생 (Broker가 LWT 자동 발행)
    Online --> Offline: 정상 종료 (Disconnect 전 Offline 발행)
```

### 3.1. 연결 유지 (Keep-Alive)

- **주기**: `60초`.

### 3.2. 상태 보고 토픽 (Birth / LWT)

- **Topic**: `exsaver/cmg/{cmg_id}/status`
- **QoS**: `1`
- **Retain**: `true` (서버가 나중에 접속해도 최종 상태를 알 수 있도록 유지)

**Payload (Birth Message - 연결 성공 시 CMG가 발행)**

```json
{
  "status": "online",
  "ts": "2026-02-26T12:00:00.000Z",
  "ip_address": "192.168.1.100"
}
```

**Payload (LWT Message - 연결 시 Broker에 사전 등록)**

```json
{
  "status": "offline",
  "ts": "2026-02-26T12:00:00.000Z"
}
```

---

## 4. 데이터 전송 및 제어 페이로드 규격

본 시스템은 네트워크 대역폭 절감과 시스템 안정성을 동시에 확보하기 위해 **하이브리드 페이로드 구조**를 채택합니다.

1. 초고빈도로 발생하는 **수집 데이터(Telemetry)**는 트래픽 최소화를 위해 **약어(Short Key)**를 사용합니다.
2. 시스템 안전과 직결되는 **제어 명령(Command)** 및 **이벤트(Event)**는 가독성 및 휴먼 에러 방지를 위해 **풀 단어(Full Word)**를 사용합니다.

### 4.1. LCU 전력 데이터 (Telemetry: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/data`
- **구조**: PCB 온도(`pt`)와 채널별 데이터 배열(`ch`)을 포함한 약어 JSON.

```json
{
  "ts": "2026-02-27T09:00:00.000Z",
  "pt": 42.5,
  "ch": [
    {
      "n": 1,
      "s": 1,
      "w": 150.5,
      "v": 220.1,
      "a": 0.68,
      "hz": 59.9,
      "pf": 0.95,
      "sw": 0.0,
      "cw": 10500.5,
      "cs": 120.0
    },
    {
      "n": 2,
      "s": 0,
      "w": 0.0,
      "v": 220.1,
      "a": 0.0,
      "hz": 59.9,
      "pf": 0.0,
      "sw": 15.5,
      "cw": 5000.0,
      "cs": 450.5
    }
  ]
}
```

** 수집 데이터 약어 사전 (Short Key Dictionary)**
CMG 개발 시 아래의 약어 매핑 테이블을 반드시 준수하여 데이터를 생성해 주시기 바랍니다.

| 약어 (Key) | 원본 명칭 (Full Word) | 데이터 타입 | 설명 및 단위                                                  |
| :--------- | :-------------------- | :---------- | :------------------------------------------------------------ |
| `ts`       | timestamp             | String      | 측정 시간 (ISO 8601 포맷, UTC 기준)                           |
| `pt`       | pcb_temp_c            | Float       | LCU 기판 내부 온도 (화재 예방 및 수명 모니터링용, ℃)          |
| `ch`       | channels              | Array       | 하위 채널(아울렛)별 전력 데이터 배열                          |
| `n`        | outlet_no             | Integer     | LCU 내 채널/아울렛 번호 (1 ~ 6)                               |
| `s`        | status                | Integer     | 릴레이 현재 상태 (`1` = ON, `0` = OFF)                        |
| `w`        | power_w               | Float       | 유효 전력 (W)                                                 |
| `v`        | voltage_v             | Float       | 전압 (V)                                                      |
| `a`        | current_a             | Float       | 전류 (A)                                                      |
| `hz`       | frequency_hz          | Float       | 주파수 (Hz)                                                   |
| `pf`       | power_factor          | Float       | 역률 (0.0 ~ 1.0)                                              |
| `sw`       | saved_w               | Float       | 현재 차단(OFF) 상태로 인해 실시간 절감 중인 순시 대기전력 (W) |
| `cw`       | cumulative_power_wh   | Float       | 기기 최초 설치 후 지금까지의 누적 사용 전력량 (Wh)            |
| `cs`       | cumulative_saved_wh   | Float       | 기기 최초 설치 후 지금까지 아낀 누적 절감 전력량 (Wh)         |

### 4.2. 전체 제어 명령어 리스트 (Command: Server ➔ CMG)

- **Topic**: `exsaver/cmg/{cmg_id}/cmd`
- **정책**: 모든 제어 명령은 `cmd_type`으로 구분하며, 다중 채널 동시 제어 시 배열을 사용합니다.

| `cmd_type`        | 목적 및 설명                                                    | Target Device |
| :---------------- | :-------------------------------------------------------------- | :------------ |
| `RELAY_CONTROL`   | 특정 LCU의 단일/복수 릴레이 채널 전원 ON/OFF 제어 (동기화 제어) | LCU           |
| `PROVISION`       | 미할당 기기(LCU/RTU)에 NMK를 주입하여 사설 PLC 망(AVLN) 결속    | LCU, RTU      |
| `RESTORE_NETWORK` | 고장/교체된 새 CMG에 기존 현장 암호망(NMK) 일괄 주입 및 망 복구 | CMG           |
| `SET_RTU_GROUP`   | 인터넷 단절 대비용 RTU 오프라인 로컬 제어 대상(매핑) 주입       | RTU           |

**[명령어별 페이로드 상세 규격]**

**① RELAY_CONTROL (다중 채널 동시 제어)**

```json
{
  "cmd_id": "req-1001",
  "cmd_type": "RELAY_CONTROL",
  "target_id": "lcu_001122334402",
  "channels": [
    { "outlet_no": 1, "action": "OFF" },
    { "outlet_no": 2, "action": "OFF" }
  ]
}
```

**② SET_RTU_GROUP (RTU 오프라인 생존형 로컬 제어 주입)**

```json
{
  "cmd_id": "req-1002",
  "cmd_type": "SET_RTU_GROUP",
  "target_id": "rtu_001122334405",
  "button_no": 1,
  "group_targets": [
    { "lcu_id": "lcu_001122334402", "outlet_no": 1, "action": "OFF" }
  ]
}
```

### 4.3. 전체 응답 및 이벤트 리스트 (Event: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/event/{event_type}`
- **정책**: 서버의 제어 명령(Command)에 대한 수행 결과(ACK) 또는 비동기 이벤트를 보고합니다.

| `event_type`    | 발생 조건 및 목적                               |
| :-------------- | :---------------------------------------------- |
| `control_ack`   | `RELAY_CONTROL` 수행 성공/실패 결과 보고        |
| `provision_ack` | `PROVISION` 망 결속 완료 여부 보고              |
| `restore_ack`   | `RESTORE_NETWORK` 적용 완료 여부 보고           |
| `rtu_group_ack` | `SET_RTU_GROUP` 내부 메모리 저장 완료 여부 보고 |

**[이벤트 페이로드 공통 규격]**

```json
{
  "cmd_id": "req-1001",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED", // 또는 "FAILED"
  "message": "Relay control executed successfully"
}
```

---

## 5. 현장 시운전(Provisioning) 및 유지보수 시나리오

본 시스템은 공사 현장의 다양한 변수와 휴먼 에러를 방어하기 위해 다음과 같은 시나리오를 지원합니다. CMG 및 단말기 펌웨어는 서버의 유연한 대처를 돕기 위해 신속하고 안정적인 통신을 보장해야 합니다.

### 5.1. 표준 시운전 (Standard Provisioning)

가장 이상적인 현장 설치 및 망 결속 과정입니다.

1. **설치 및 채득**: 시공자가 기기를 설치하며 바코드(MAC, DAK)를 서버에 업로드.
2. **도면 매핑**: 서버 UI에서 도면과 기기 정보 결합.
3. **망 결속 (PROVISION)**: 서버가 CMG에 `PROVISION` 명령 발송.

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

### 5.2. 최악의 현장 시운전 (바코드 누락/접근 불가 시)

**[현장 상황]**: 시공자가 바코드를 스캔하지 않고 이중바닥(Access Floor)을 덮어버린 후 전원을 인가한 상태. 물리적으로 기기 DAK를 눈으로 확인할 수 없습니다.
이 경우, CMG는 해당 미할당 기기들을 **'공용망(Public Network)' 상태에서 감지하여 임시로 서버에 데이터를 올려보내야 합니다.** 서버는 다음 2가지 방식으로 기기를 역추적하여 맵핑합니다.

**① 물리적 식별 방식 (Relay Chattering)**

- **동작**: 서버가 공용망에 떠 있는 특정 LCU에게 1초 간격으로 `RELAY_CONTROL` (ON/OFF 반복) 명령을 발송합니다.
- **결과**: 현장 관리자가 이중바닥 아래에서 들리는 "딸깍, 딸깍" 릴레이 소리를 듣고 해당 기기의 물리적 위치를 찾아내어 UI에서 맵핑합니다.

**② 부하 매칭 방식 (Load Matching)**

- **동작**: 현장 관리자가 위치를 알고 싶은 콘센트에 500W 이상의 고부하 전열기기(헤어드라이어 등)를 꽂고 켭니다.
- **결과**: 서버는 공용망에서 수집되는 `data` 토픽 중, 순식간에 `power_w`가 500W 이상 치솟는 기기를 즉시 화면 최상단에 띄워 맵핑을 유도합니다.

### 5.3. 하드웨어 무중단 교체 (RESTORE_NETWORK)

**[현장 상황]**: 메인 CMG가 낙뢰 등으로 고장 나 새 CMG로 교체한 상황. 하위 128대의 LCU는 이중바닥 아래에 있어 건드릴 수 없습니다.
서버는 하위 기기 재시운전의 고통을 없애기 위해, 새 CMG에게 기존 망 암호를 강제로 주입합니다.

1. **망 복구 (RESTORE_NETWORK)**: 서버가 새 CMG에 아래 명령 발송.

   ```json
   {
     "cmd_id": "restore-001",
     "cmd_type": "RESTORE_NETWORK",
     "nmk_key": "Arsenal2026",
     "child_ids": ["lcu_001122334402", "lcu_001122334403"]
   }
   ```

2. **결과**: 새 CMG가 자신의 NMK를 기존 암호로 덮어쓰고 PLC 망에 합류하여, 하위 LCU들의 통신을 즉시 재개합니다. (현장 재시운전 0건)

## 6. 장애 대응 및 데이터 보정 (Buffering) 정책

현장 인터넷 장애 발생 시, CMG는 통신 단절 구간의 데이터를 유실하지 않고 보관해야 합니다.

1. **버퍼링**: 네트워크 단절이 감지되면 CMG는 하위 기기 데이터를 내부 스토리지(eMMC)에 임시 저장(SQLite 등)합니다.
2. **복구 시 Bulk 전송**: 네트워크가 복구되면, 임시 저장된 과거 데이터를 배열로 묶어 `bulk` 토픽으로 일괄 전송합니다. (현재 시간에 수집되는 실시간 데이터 송신과 병렬 처리되어야 합니다.)

- **Topic**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/bulk`
- _상세 전송 건수 제한 및 압축 여부는 추후 협의를 통해 결정합니다._
