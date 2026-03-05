# EXSAVER 2.0 Edge Gateway (CMG) 연동 규격서

**문서 버전**: v1.0.0 (Draft)<br>
**작성일**: 2026-02-27<br>
**대상**: EXSAVER 2.0 플랫폼 서버 ↔ CMG(현장 엣지 게이트웨이) 연동 개발자

<br><br>

> ⚠️ **주의 및 일러두기**<br>
> 본 문서(Draft)에는 연동 하드웨어 개발 파트너사와 **아직 최종 협의되지 않은 기능 및 통신 스펙이 일부 임의로 작성되어 포함**되어 있습니다. 해당 내용들은 추후 기술 미팅 및 펌웨어 구현 가능 여부 검토에 따라 변경될 수 있습니다.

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

<br><br><br><br>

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
  "ts": "2026-02-27T12:00:00.000Z",
  "ip_address": "192.168.1.100"
}
```

**Payload (LWT Message - 연결 시 Broker에 사전 등록)**

```json
{
  "status": "offline",
  "ts": "2026-02-27T12:00:00.000Z"
}
```

<br><br><br><br>

---

## 4. 데이터 전송 및 제어 페이로드 규격

본 시스템은 네트워크 대역폭 절감과 시스템 안정성을 동시에 확보하기 위해 **하이브리드 페이로드 구조**를 채택합니다.

1. 초고빈도로 발생하는 **수집 데이터(Telemetry)**는 트래픽 최소화를 위해 **약어(Short Key)**를 사용합니다.
2. 시스템 안전과 직결되는 **제어 명령(Command)** 및 **이벤트(Event)**는 가독성 및 휴먼 에러 방지를 위해 **전체 단어(Full Word)**를 사용합니다.

### 4.1. LCU 전력 데이터 (Telemetry: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/data`
- **구조**: LCU 공통 환경 데이터(전압, 주파수, 온도)와 하위 채널별 데이터 배열(`ch`)을 분리하여 중복 트래픽을 극단적으로 최소화한 약어 JSON.

**[데이터 페이로드 예시 (4채널 LCU 기준)]**
_(주의: 6채널 LCU의 경우 `ch` 배열 안에 "n": 1 부터 "n": 6 까지 총 6개의 객체가 모두 포함되어야 합니다.)_

```json
{
  "ts": "2026-02-27T09:00:00.000Z",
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
      "s": 0,
      "w": 0.0,
      "a": 0.0,
      "pf": 0.0,
      "sw": 3.2,
      "cw": 800.5,
      "cs": 55.2
    }
  ]
}
```

**수집 데이터 약어 사전 (Short Key Dictionary)**
CMG 개발 시 아래의 약어 매핑 테이블을 반드시 준수하여 데이터를 생성해 주시기 바랍니다.

**[LCU 공통 데이터]**
| 약어 (Key) | 원본 명칭 (Full Word) | 데이터 타입 | 설명 및 단위 |
| :--- | :--- | :--- | :--- |
| `ts` | timestamp | String | 측정 시간 (ISO 8601 포맷, UTC 기준) |
| `v` | voltage_v | Float | LCU 입력단 전압 (V) |
| `hz` | frequency_hz | Float | LCU 입력단 교류 주파수 (Hz) |
| `pt` | pcb_temp_c | Float | LCU 기판 내부 온도 (화재 예방 및 수명 모니터링용, ℃) |
| `ch` | channels | Array | 하위 채널별 개별 전력 데이터 배열 |

**[채널별 개별 데이터 (`ch` 배열 내부)]**
| 약어 (Key) | 원본 명칭 (Full Word) | 데이터 타입 | 설명 및 단위 |
| :--- | :--- | :--- | :--- |
| `n` | ch_no | Integer | LCU 내 물리적 채널 번호 (4채널은 1-4, 6채널은 1-6) |
| `s` | status | Integer | 릴레이 현재 물리적 상태 (`1` = ON, `0` = OFF) |
| `w` | power_w | Float | 해당 채널의 유효 전력 (W) |
| `a` | current_a | Float | 해당 채널의 전류 (A) |
| `pf` | power_factor | Float | 해당 채널 부하의 역률 (0.0 ~ 1.0) |
| `sw` | saved_w | Float | 현재 차단(OFF) 상태로 인해 실시간 절감 중인 순시 대기전력 (W) |
| `cw` | cumulative_power_wh | Double 또는 Integer | 기기 최초 설치 후 지금까지의 누적 사용 전력량 (Wh) |
| `cs` | cumulative_saved_wh | Double 또는 Integer | 기기 최초 설치 후 지금까지 아낀 누적 절감 전력량 (Wh) |

> ⚠️ **[펌웨어 개발 시 누적 데이터(cw, cs) 타입 주의사항]**
> `cw`와 `cs` 데이터는 시간이 지남에 따라 값이 매우 커집니다. 이를 C/C++의 32-bit `float` 자료형으로 누산할 경우, 약 1,600만(16,777,216)을 넘어서는 순간부터 정밀도 손실(Precision Loss)이 발생하여 미세 전력량이 누적되지 않고 멈추는 치명적인 버그가 발생합니다.
> **반드시 64-bit `double` 형을 사용하거나, 소수점을 버린 `uint32_t` (Integer) 자료형을 사용하여 정수형 Wh 단위로 전송**해 주시기 바랍니다.

### 4.2. 전체 제어 명령어 리스트 (Command & Event)

- **명령(Command) 토픽 (Server ➔ CMG)**: `exsaver/cmg/{cmg_id}/cmd`
- **응답(Event/Ack) 토픽 (CMG ➔ Server)**: `exsaver/cmg/{cmg_id}/event/{cmd_type}_ack`
- **응답 정책**: CMG는 명령을 수신하고 처리한 뒤, 반드시 요청받은 `cmd_id`를 포함하여 성공/실패 여부를 응답해야 합니다. 조회(GET) 명령의 경우 응답 페이로드의 `data` 객체 안에 결과값을 담아 회신합니다.

명령어는 목적에 따라 5가지 카테고리로 분류됩니다.

#### 카테고리 1: 제어 및 모니터링 (Control & Monitor)

| `cmd_type`      | 목적 및 설명                                                   | Target |
| :-------------- | :------------------------------------------------------------- | :----- |
| `RELAY_CONTROL` | 특정 LCU의 단일/복수 릴레이 채널 전원 ON/OFF 제어              | LCU    |
| `POLL_DATA`     | 주기적 보고(1분)를 기다리지 않고, 즉시 최신 전력 데이터를 수집 | LCU    |

**[RELAY_CONTROL 페이로드 예시]**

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
```

**[POLL_DATA (즉시 데이터 수집) 페이로드 예시]**
_(주의: 구조적 일관성을 위해, POLL_DATA의 응답(ACK)에는 전력 데이터를 직접 담지 않습니다. CMG는 수신 즉시 'COMPLETED' 응답을 보낸 후, 1분 주기를 기다리지 않고 즉시 표준 `data` 토픽으로 전력 데이터를 강제 발행(Force Publish)해야 합니다.)_

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-1002",
  "cmd_type": "POLL_DATA",
  "target_id": "lcu_001122334402"
}

// [응답] CMG ➔ Server (Topic: .../event/poll_data_ack)
{
  "cmd_id": "req-1002",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "message": "Telemetry data will be published immediately via data topic"
}
```

#### 카테고리 2: 네트워크 및 장비 프로비저닝 (Network & Provision)

| `cmd_type`           | 목적 및 설명                                                          | Target   |
| :------------------- | :-------------------------------------------------------------------- | :------- |
| `PROVISION`          | 미할당 기기(LCU/RTU)에 NMK를 주입하여 사설 망(AVLN) 결속              | LCU, RTU |
| `UNPROVISION`        | 기기 삭제. 망에서 이탈시키고 공장초기화(NMK 초기화) 상태로 전환       | LCU, RTU |
| `RESTORE_NETWORK`    | 고장 교체된 새 CMG에 기존 현장 암호망(NMK) 일괄 주입                  | CMG      |
| `GET_NETWORK_INFO`   | CMG 산하 사설망(NMK)에 정상 연결된 하위 기기 리스트 조회 (백업용)     | CMG      |
| `SCAN_UNPROVISIONED` | 현재 공용망(Public Network)에 대기 중인 미등록 기기 목록 스캔 및 조회 | CMG      |

**[GET_NETWORK_INFO 페이로드 예시]**

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-2001",
  "cmd_type": "GET_NETWORK_INFO",
  "target_id": "cmg_001122334401"
}
```

**[SCAN_UNPROVISIONED (미등록 기기 스캔) 페이로드 예시]**
_(참고: 서버에서 시운전 맵핑 UI의 '기기 찾기' 버튼을 눌렀을 때 발송됩니다.)_

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-2002",
  "cmd_type": "SCAN_UNPROVISIONED",
  "target_id": "cmg_001122334401"
}

// [응답] CMG ➔ Server (Topic: .../event/scan_unprovisioned_ack)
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

#### 카테고리 3: 환경 설정 및 정책 (Config & Policy)

| `cmd_type`        | 목적 및 설명                                             | Target |
| :---------------- | :------------------------------------------------------- | :----- |
| `SYNC_TIME`       | 장비 내장 RTC 시간 동기화 (오프라인 스케줄 작동을 위함)  | ALL    |
| `SET_STANDBY_CFG` | 대기전력 차단 기능 설정 (차단 기준 전력 W, 대기 시간 등) | LCU    |
| `GET_STANDBY_CFG` | 현재 기기에 적용된 대기전력 차단 설정값 조회             | LCU    |
| `SET_SCHEDULE`    | 인터넷 단절 대비 현장 오프라인 스케줄 주입               | CMG    |
| `GET_SCHEDULE`    | 현재 CMG에 저장된 스케줄 리스트 조회                     | CMG    |

**[SYNC_TIME 페이로드 예시]**

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3002",
  "cmd_type": "SYNC_TIME",
  "target_id": "cmg_001122334401",
  "timestamp": "2026-02-27T17:30:00.000Z"
}
```

**[SET_STANDBY_CFG 페이로드 예시]**

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-3001",
  "cmd_type": "SET_STANDBY_CFG",
  "target_id": "lcu_001122334402",
  "channels": [
    {
      "ch_no": 1,
      "is_enabled": true,
      "threshold_w": 5.0, // 5W 이하로 떨어지면 대기전력으로 간주
      "delay_sec": 300 // 300초(5분) 지속 시 차단
    }
  ]
}
```

**[SET_SCHEDULE 페이로드 예시]**
_(참고: LCU의 하드웨어 한계를 고려하여, 스케줄의 저장 및 실행 주체는 메인 게이트웨이인 CMG가 담당합니다. CMG가 자체 시계를 보고 시간이 되면 하위 LCU들에게 개별 제어 명령을 하달합니다.)_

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
      "days": ["MON", "TUE", "WED", "THU", "FRI"], // 작동 요일
      "actions": [
        { "lcu_id": "lcu_001122334402", "ch_no": 1, "action": "OFF" },
        { "lcu_id": "lcu_001122334403", "ch_no": 1, "action": "OFF" }
      ]
    }
  ]
}
```

#### 카테고리 4: RTU 전용 제어 (RTU Specific)

| `cmd_type`           | 목적 및 설명                                                 | Target |
| :------------------- | :----------------------------------------------------------- | :----- |
| `SET_RTU_TARGET_LCU` | RTU가 모니터링하고 제어할 관할 하위 LCU MAC 리스트 주입      | RTU    |
| `GET_RTU_TARGET_LCU` | 현재 RTU에 할당된 관할 LCU 리스트 조회                       | RTU    |
| `SET_RTU_GROUPS`     | 채널들을 묶어 논리적인 제어 그룹(번호) 생성 및 타겟 맵핑     | RTU    |
| `GET_RTU_GROUPS`     | 현재 RTU에 설정된 그룹 번호별 타겟 리스트 조회               | RTU    |
| `SET_RTU_MAP_LAYOUT` | RTU 배경 도면 이미지 URL 및 구역(터치 영역) ↔ 그룹 매핑 설정 | RTU    |
| `GET_RTU_MAP_LAYOUT` | RTU의 현재 도면 화면 및 터치 구역 설정 상태 조회             | RTU    |

**[SET_RTU_TARGET_LCU 페이로드 예시]**

- RTU가 주기적인 상태 폴링(Polling)을 수행할 대상 기기들을 지정합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4001",
  "cmd_type": "SET_RTU_TARGET_LCU",
  "target_id": "rtu_001122334405",
  "lcu_ids": ["lcu_001122334402", "lcu_001122334403"]
}
```

**[SET_RTU_GROUPS 페이로드 예시]**

- 지정된 기기들의 특정 채널들을 묶어 하나의 그룹 번호로 정의합니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4002",
  "cmd_type": "SET_RTU_GROUPS",
  "target_id": "rtu_001122334405",
  "groups": [
    {
      "group_no": 1,
      "group_name": "Zone A (Window)",
      "targets": [
        { "lcu_id": "lcu_001122334402", "ch_no": 1 },
        { "lcu_id": "lcu_001122334403", "ch_no": 1 }
      ]
    }
  ]
}
```

**[SET_RTU_MAP_LAYOUT 페이로드 예시]**

- 다운로드할 배경 도면(`bg_image_url`)과 화면상에서 터치를 감지할 구역(`touch_zones`)을 설정합니다.
- 사용자가 해당 좌표의 영역을 터치하면 매핑된 `group_no`의 타겟들이 일괄 제어됩니다.

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-4003",
  "cmd_type": "SET_RTU_MAP_LAYOUT",
  "target_id": "rtu_001122334405",
  "bg_image_url": "http://exsaver.net/assets/bg/floor2_room3_map.png",
  "touch_zones": [
    {
      "zone_id": "zone-01",
      "group_no": 1,
      "rect": { "x": 100, "y": 250, "w": 300, "h": 200 } // 터치 인식 사각형 영역 (픽셀 또는 퍼센트 단위)
    },
    {
      "zone_id": "zone-02",
      "group_no": 2,
      "rect": { "x": 450, "y": 250, "w": 300, "h": 200 }
    }
  ]
}
```

#### 카테고리 5: 시스템 유지보수 (System & Maintenance)

| `cmd_type`        | 목적 및 설명                                          | Target |
| :---------------- | :---------------------------------------------------- | :----- |
| `GET_DEVICE_INFO` | 펌웨어 버전, 하드웨어 리비전, Uptime, IP 주소 등 조회 | ALL    |
| `REBOOT`          | 장비 원격 강제 재부팅 (장애 복구용)                   | ALL    |
| `FIRMWARE_UPDATE` | 펌웨어 업데이트 시작 명령 (다운로드 URL 포함)         | ALL    |

**[GET_DEVICE_INFO 페이로드 예시]**

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-5001",
  "cmd_type": "GET_DEVICE_INFO",
  "target_id": "lcu_001122334402"
}
```

**[REBOOT 페이로드 예시]**

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-5002",
  "cmd_type": "REBOOT",
  "target_id": "cmg_001122334401"
}
```

**[FIRMWARE_UPDATE 페이로드 예시]**

```json
// [요청] Server ➔ CMG
{
  "cmd_id": "req-5003",
  "cmd_type": "FIRMWARE_UPDATE",
  "target_id": "lcu_001122334402",
  "download_url": "http://exsaver.net/firmware/lcu_v1.3.0.bin",
  "target_version": "v1.3.0",
  "checksum": "a1b2c3d4e5f6e7f8..." // 파일 무결성 검증용 해시
}
```

### 4.3. 전체 응답 및 이벤트 리스트 (Event: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/event/{cmd_type}_ack`
- **응답 100% 원칙**: 서버가 `cmd_id`를 포함하여 하달한 모든 명령(Command)은 **단 하나의 예외 없이 성공/실패 여부를 회신**해야 합니다. (예: `REBOOT` 명령 수신 시, 응답(ACK) 메시지를 먼저 Publish 한 후 1~2초 뒤에 실제 재부팅 로직을 수행할 것)

**[status 상태 코드 정의 (Enum)]**
| `status` 값 | 의미 및 조건 |
| :--- | :--- |
| `COMPLETED` | 명령이 정상적으로 수행 완료됨. 조회(GET) 명령의 경우 `data` 객체를 함께 포함함. |
| `FAILED` | 하드웨어 응답 없음, 명령 형식 오류 등으로 수행 실패. (반드시 `error_code`와 `message` 필드에 실패 사유 명시) |
| `IN_PROGRESS`| `FIRMWARE_UPDATE` 등 장시간 소요되는 작업의 진행 상태 보고 시 사용. |

**[응답 페이로드 공통 규격 - 성공 시 (제어 명령)]**

```json
{
  "cmd_id": "req-1001",
  "target_id": "lcu_001122334402",
  "status": "COMPLETED",
  "message": "Success"
}
```

**[응답 페이로드 공통 규격 - 성공 시 (조회/GET 명령)]**

```json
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

**[응답 페이로드 공통 규격 - 실패 시 1 (타겟 기기 통신 단절)]**

```json
{
  "cmd_id": "req-1002",
  "target_id": "lcu_001122334403",
  "status": "FAILED",
  "message": "Target device is offline or unreachable",
  "error_code": "ERR_DEVICE_OFFLINE"
}
```

**[응답 페이로드 공통 규격 - 실패 시 2 (잘못된 요청 파라미터)]**

```json
{
  "cmd_id": "req-1003",
  "target_id": "lcu_001122334402",
  "status": "FAILED",
  "message": "Invalid channel number: 7 (LCU supports max 6 channels)",
  "error_code": "ERR_INVALID_PARAM"
}
```

**[응답 페이로드 공통 규격 - 장기 작업 진행 중 (FIRMWARE_UPDATE 등)]**

```json
{
  "cmd_id": "req-5002",
  "target_id": "cmg_001122334401",
  "status": "IN_PROGRESS",
  "data": {
    "progress_percent": 45
  },
  "message": "Downloading firmware..."
}
```

### 4.4. 기기 자발적 상태 변화 이벤트 보고 (Autonomous Event: CMG ➔ Server)

- **Topic**: `exsaver/cmg/{cmg_id}/event/state_change`
- **목적**: 서버의 명령(`cmd`) 없이 현장에서 자발적으로 릴레이 상태가 변경된 경우, 1분 주기의 데이터 수집(`data`)을 기다리지 않고 **즉시(Instant) 서버에 상태 변화를 보고**하여 웹 대시보드 UI를 실시간으로 동기화하기 위함입니다.
- **발생 조건**:
  1. RTU(터치 패널)에서 물리적 버튼 조작으로 로컬 제어가 발생했을 때.
  2. CMG에 저장된 내부 오프라인 스케줄(타이머)에 의해 제어가 발생했을 때.
  3. 대기전력 차단 기능에 의해 LCU가 스스로 전원을 차단했을 때.
  4. 기기 재부팅(정전 복구, 시스템 리셋 등)으로 인해 릴레이가 초기화되었을 때.

**[상태 변화 이벤트 페이로드 규격]**

- 자발적 이벤트이므로 서버가 발급한 `cmd_id` 필드가 존재하지 않습니다.
- 변경된 원인(`trigger_type`)과 주체(`trigger_id`)를 명시하여 서버가 감사 로그(Audit Log)를 남길 수 있도록 합니다.

```json
{
  "event_type": "STATE_CHANGE",
  "target_id": "lcu_001122334402",
  "trigger_type": "REBOOT", // 발생 원인 (Enum: RTU, SCHEDULE, STANDBY_CUTOFF, MANUAL, REBOOT)
  "trigger_id": "power_cycle", // 제어를 수행한 주체의 ID (스케줄 ID, RTU ID, 또는 발생 사유)
  "channels": [
    { "ch_no": 1, "action": "OFF" },
    { "ch_no": 2, "action": "OFF" }
  ],
  "ts": "2026-02-27T16:05:00.000Z"
}
```

**[trigger_type (발생 원인) 정의]**
| `trigger_type` | 설명 및 `trigger_id` 매칭 |
| :--- | :--- |
| `RTU` | 벽면 터치 스위치에 의한 조작. (`trigger_id`에 해당 RTU ID 기입) |
| `SCHEDULE` | CMG 내장 스케줄에 의한 동작. (`trigger_id`에 해당 스케줄 ID 기입) |
| `STANDBY_CUTOFF` | 대기전력 초과 감지로 인한 자동 차단. (`trigger_id` 생략 또는 "auto" 기입) |
| `MANUAL` | 하드웨어 본체 물리 버튼/스위치에 의한 강제 조작. (있는 경우) |
| `REBOOT` | 정전 복구, 시스템 오류 등으로 인한 장비 재부팅 및 릴레이 초기화. (`trigger_id`에 "power_cycle", "watchdog" 등 사유 기입) |

<br><br><br><br>

---

## 5. 현장 시운전(Provisioning) 및 유지보수 시나리오

본 시스템은 공사 현장의 다양한 변수와 휴먼 에러를 방어하기 위해 다음과 같은 시나리오를 지원합니다. CMG 및 단말기 펌웨어는 서버의 유연한 대처를 돕기 위해 신속하고 안정적인 통신을 보장해야 합니다.

### 5.1. 표준 시운전 (Standard Provisioning)

가장 이상적인 현장 설치 및 망 결속 과정입니다.

1. **설치 및 채득**: 시공자가 기기를 설치하며 바코드(MAC, DAK)를 서버에 업로드.
2. **도면 매핑**: 서버 UI에서 도면과 기기 기기 정보 결합.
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

<br><br><br><br>

---

## 6. 장애 대응 및 데이터 보정 (Buffering) 정책

현장 인터넷 장애 발생 시, CMG는 통신 단절 구간의 데이터를 유실하지 않고 보관해야 합니다.

1. **버퍼링**: 네트워크 단절이 감지되면 CMG는 하위 기기 데이터를 내부 스토리지(eMMC)에 임시 저장(SQLite 등)합니다.
2. **복구 시 Bulk 전송**: 네트워크가 복구되면, 임시 저장된 과거 데이터를 배열로 묶어 `bulk` 토픽으로 일괄 전송합니다. (현재 시간에 수집되는 실시간 데이터 송신과 병렬 처리되어야 합니다.)

- **Topic**: `exsaver/cmg/{cmg_id}/lcu/{lcu_id}/bulk`
- _상세 전송 건수 제한 및 압축 여부는 추후 협의를 통해 결정합니다._
