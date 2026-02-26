# EXSAVER 2.0 Edge Gateway (CMG) 연동 규격서

**문서 버전**: v1.0.0 (Draft)
**작성일**: 2026-02-26
**대상**: EXSAVER 2.0 플랫폼 서버 ↔ CMG(현장 엣지 게이트웨이) 연동 개발자

---

## 1. 시스템 아키텍처 및 역할 정의

본 시스템은 중앙 클라우드 서버와 현장의 CMG 간 MQTT 프로토콜을 사용하여 비동기 통신을 수행합니다. CMG는 하위 LCU/RTU와 전력선 통신(PLC)을 수행하며, 서버와 현장 장비 간의 제어 및 데이터를 중계하는 투명한 미들웨어 역할을 담당합니다.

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
- **Client ID**: `CMG_{cmg_mac_address}` (충돌 방지를 위해 MAC 주소 사용 권장)

### 2.2. 토픽(Topic) 계층 구조
모든 통신은 아래의 6단계 계층 구조를 따릅니다.
`exsaver/{site_id}/{building_id}/{floor_id}/{area_id}/{cmg_id}/{device_type}/{device_id}/{msg_type}`

> **참고**: 연동 초기에는 `{site_id}`부터 `{cmg_id}`까지의 값을 환경변수나 설정 파일로 주입받아 고정값으로 사용합니다.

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
- **주기**: `60초` 권장. 

### 3.2. 상태 보고 토픽 (Birth / LWT)
- **Topic**: `exsaver/.../{cmg_id}/cmg/{cmg_id}/status`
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

## 4. 데이터 전송 페이로드 규격 (Telemetry & Command)

### 4.1. LCU 전력 데이터 (CMG ➔ Server)
- **Topic**: `exsaver/.../{cmg_id}/lcu/{lcu_id}/data`
- **QoS**: `0` (대량 데이터이므로 0 사용)
- **주기**: 1분 단위 전송 권장.
- **구조**: LCU 본체 공통 데이터(온도 등)와 하위 채널(Outlet) 배열을 포함하는 JSON 객체.

**Payload (PCB 온도 및 순시/누적 절감량 포함)**
```json
{
  "ts": "2026-02-26T12:01:00.000Z",
  "pcb_temp_c": 42.5,
  "channels": [
    {
      "outlet_no": 1,
      "st": "ON",
      "power_w": 150.5,
      "voltage_v": 220.1,
      "current_a": 0.68,
      "frequency_hz": 59.9,
      "power_factor": 0.95,
      "saved_w": 0.0,
      "cumulative_power_wh": 10500.5,
      "cumulative_saved_wh": 120.0
    },
    {
      "outlet_no": 2,
      "st": "OFF",
      "power_w": 0.0,
      "voltage_v": 220.1,
      "current_a": 0.0,
      "frequency_hz": 59.9,
      "power_factor": 0.0,
      "saved_w": 15.5,
      "cumulative_power_wh": 5000.0,
      "cumulative_saved_wh": 450.5
    }
  ]
}
```

### 4.2. 제어 명령 수신 (Server ➔ CMG)
- **Topic**: `exsaver/.../{cmg_id}/cmd`
- **QoS**: `1` (유실 방지)

**Payload (1번 LCU의 2번 채널 릴레이 차단 명령)**
```json
{
  "cmd_id": "req-998877",
  "target_type": "lcu",
  "target_id": "lcu-01",
  "outlet_no": 2,
  "action": "OFF"
}
```

---

## 5. 프로비저닝 (시운전) 시퀀스

현장 시운전 시, 서버는 미할당 기기를 특정 CMG 산하의 사설 네트워크(AVLN)로 편입시키기 위해 DAK(Device Access Key) 기반의 프로비저닝 명령을 내립니다. (내부 전력선 통신 칩셋 제어는 CMG가 자체적으로 수행합니다.)

```mermaid
sequenceDiagram
    participant S as Server
    participant B as MQTT Broker
    participant C as CMG (CCO)
    participant L as LCU/RTU

    S->>B: Publish: /cmd (cmd_type: PROVISION)
    B->>C: Deliver MQTT Command
    Note over C, L: DAK를 이용하여 NMK 주입 (PLC 통신망 결속)
    C->>L: Set NMK with DAK (1234567890abcdef)
    L-->>C: Join Network Success (Reboot)
    C->>B: Publish: /event/provision (COMPLETED)
    B->>S: Deliver Provisioning Result
```

**프로비저닝 지시 Payload (Server ➔ CMG)**
- **Topic**: `exsaver/.../{cmg_id}/cmd`
```json
{
  "cmd_id": "prov-001",
  "cmd_type": "PROVISION",
  "target_mac": "00:11:22:33:44:55",
  "dak_key": "1234567890abcdef",
  "nmk_key": "Arsenal2026"
}
```

**프로비저닝 결과 보고 Payload (CMG ➔ Server)**
- **Topic**: `exsaver/.../{cmg_id}/event/provision`
```json
{
  "cmd_id": "prov-001",
  "target_mac": "00:11:22:33:44:55",
  "status": "COMPLETED",
  "message": "Successfully joined AVLN"
}
```

---

## 6. 장애 대응 및 데이터 보정 (Buffering) 정책

현장 인터넷 장애 발생 시, CMG는 통신 단절 구간의 데이터를 유실하지 않고 보관해야 합니다.
1. **버퍼링**: 네트워크 단절이 감지되면 CMG는 하위 기기 데이터를 내부 스토리지(eMMC)에 임시 저장(SQLite 등 활용 권장)합니다.
2. **복구 시 Bulk 전송**: 네트워크가 복구되면, 임시 저장된 과거 데이터를 배열로 묶어 `bulk` 토픽으로 일괄 전송합니다. (현재 시간에 수집되는 실시간 데이터 송신과 병렬 처리되어야 합니다.)

- **Topic**: `exsaver/.../{cmg_id}/lcu/{lcu_id}/bulk`
- *상세 전송 건수 제한 및 압축 여부는 추후 협의를 통해 결정합니다.*