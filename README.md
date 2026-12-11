# SerialLink — KS X 3267 스마트팜 통합 제어기

> 스마트 온실용 **KS X 3267** (RS485 Modbus RTU) 표준 통합 제어기의 마스터·슬레이브·HMI·백엔드
> 를 직접 구현하고 **표준 적합성을 전수 검증**한 기록의 공개 스냅샷입니다.
> 2026년 하반기 갱신(v1.2)에서는 검증 **이후** — 남의 장비와 물려 보고, 제어기 혼자 30일을 버티게 하고,
> 표준 위에 자동 제어를 얹은 이야기 — 를 더했습니다.
> v1.3 에서는 시야를 넓혀, 이 제어기가 놓인 **제품군 전체**와 **두 서버 사이의 이전 과정**을 더했습니다.

**개발 프로젝트**. 이 저장소는 실 개발 저장소(사설) 의 아키텍처·설계·블로그 원고를
독자가 참조할 수 있도록 정리한 공개 스냅샷이며, 실 소스와 운영 좌표는 포함하지 않습니다.

---

## 제품군에서 이 저장소의 자리

통합제어기는 같은 이름 아래 만든 장치들 가운데 한 갈래다. 앞에는 서버가 모든 것을 판단하던 키트가 있었고, 옆에는 냉장고 안에 재배실을 넣은 완제품이 있다.

| 갈래 | 무엇 | 어디서 읽나 |
|---|---|---|
| 키트 1·2세대, 통합제어기 초기형 | 서버가 판단하던 초기 장치들 | [docs/product-family.md](docs/product-family.md) |
| 냉장고팜 3세대 · 5세대 | 완제품과 그 다음 세대 개발기 | [냉장고팜 쇼케이스](https://github.com/yeyebee/refrigerator-farm-showcase) |
| **KS X 3267 통합제어기** | 표준 RS485 로 여러 제조사 노드를 묶는 온실용 제어기 | **이 저장소** |
| 레거시 서버 → Rust 포털 | 위 장치들을 받는 두 서버와, 옮기는 중인 과정 | [docs/server-migration.md](docs/server-migration.md) |

세대를 건너며 같은 방향으로 움직인 것이 둘 있다. **판단이 서버에서 장치로 내려왔고**, 보드 사이의 약속이 **우리끼리의 형식에서 표준으로** 옮겨 갔다.

---

## 무엇을 만들었나

**하드웨어 — 3-tier 구성**

- **Master (ESP32-S3)** — RS485 마스터. KS X 3267 프로토콜, 슬레이브 폴링, MQTT 업링크, HMI 링크.
  로컬 이력(1분 × 30일, 플래시) · SD 카드 CSV 반출 · 자동 제어 규칙 엔진.
- **Slave (ESP32-S3, 초기 세대는 ESP32-C3)** — 센서·구동기 노드. 표준 default map 준수.
  kind (CO2 / EC / soil / demo / act / dummy / vendor) 별 sdkconfig 프로필. 마스터와 같은 회로를 쓴다 (ADR-009).
- **HMI (JC-ESP32P4-M3)** — LVGL 터치 UI (800×1280 패널을 가로 1280×800 으로 사용), UART 링크로 master 와 연결.
  RTC 를 가진 쪽이라 제어기의 시각원이기도 하다.

**서버 — Rust + SvelteKit**

- **Backend**: Axum + sqlx + TimescaleDB + MQTT ingest + VAPID push
- **Frontend**: SvelteKit static build (30+ cards, 실시간 WS, KsxVerify widget)

**표준 스택**

- **KS X 3267**: RS485 Modbus RTU 인터페이스 (2022). 센서·구동기·제어기 프로토콜.
- **KS X 3286**: 자동등록 노드 (vendor spec 기반 non-default map). 마스터 통합 완료.
- **KS X 3269**: 센서 메타데이터 (unit, range). 참조.

---

## 검증 결과

- 디폴트 레지스터 맵 범위 표준 명령 **전수 PASS**
- 검증 과정과 직후 재검토에서 **자체 구현의 표준 비적합 4건 발견·수정 완료**
  - #1 cmd 블록 필드 순서 역전
  - #2 응답 영역 write 미보호
  - #3 워드 인코딩
  - #4 회사코드 0xFEED (검증 완료를 넘긴 시점 발견)
- **KS X 3286 시연 시나리오** 정상 동작 (vendor spec 노드 통합)

상세: [docs/verification.md](docs/verification.md) · [docs/vendor-spec.md](docs/vendor-spec.md)

---

## 검증 이후 (v1.2 에서 더한 것)

전수 검증은 **우리 마스터와 우리 슬레이브 사이**의 일이었다. 그 뒤에 나온 것들:

- **남의 장비와 물려 보고 배운 것** — 계측 도구가 결함을 만들거나 가린 사례, 원문 재대조로 뒤집힌 판정(제어권 레지스터),
  단일 버스, 타이밍, "진실원이 둘이면 갈라진다", 제어기 단독 30일 이력과 시계.
  → [docs/field-lessons.md](docs/field-lessons.md)
- **자동 제어** — 표준이 다루지 않는 센서·스케줄·간격 규칙을, 표준 명령만 쓰는 엔진으로 마스터에 얹었다.
  우선순위 병합, 수동 조작 보류, 명령 되짚기, 전이 기록, 상태 없는 HMI 편집기.
  → [docs/automation.md](docs/automation.md)
- **표시부만 있는 EC 측정기를 표준 노드로** — 측정기 내부 ADC 의 I2C 버스를 끼어들지 않고 엿들어 화면과 같은 값을 버스에 올린다.
  → [docs/ec-terminal-sniffer.md](docs/ec-terminal-sniffer.md)
- **하드웨어·펌웨어 현황** — 노드의 S3 통합, 전시용 데모·구동기 프로파일, HMI 칩 리비전별 빌드, 호스트 테스트.
  → [firmware/README.md](firmware/README.md)

v1.0 문서의 서술 가운데 이후 바뀐 것은 지우지 않고 그 자리에 정정 표시를 붙였다
(예: [verification.md](docs/verification.md) 의 N-5).

---

## 저장소 구성

```
seriallink-showcase/
├── README.md                # ← 지금 이 파일
├── LICENSE                  # MIT
├── blog-post.md             # 블로그 원고 (전 과정 서사 · 14장 · 약 1200 lines)
├── docs/
│   ├── architecture.md      # 시스템 전체 아키텍처
│   ├── verification.md      # KS X 3267 전수 검증 방법론·결과·비적합 4건
│   ├── field-lessons.md     # 검증 이후 — 남의 장비와 물려 보고 배운 것 (v1.2)
│   ├── automation.md        # 자동 제어 — 표준 위에 얹은 규칙 엔진 (v1.2)
│   ├── ec-terminal-sniffer.md  # 표시부만 있는 측정기를 표준 노드로 (v1.2)
│   ├── discovery.md         # 사설 확장 §5.1 — per-port GPIO + 3-tier addr fallback
│   ├── vendor-spec.md       # KS X 3286 자동등록 노드 통합
│   ├── operations.md        # 검증 이후 운영 편의성 (async purge · sensor prune · addr · alias)
│   ├── stack-decisions.md   # ADR (스택 선택 근거 — Rust/Timescale/SvelteKit/LVGL 등, ADR-010~012 추가)
│   ├── mqtt-topics.md       # MQTT topic 스키마 + payload 예시 + backend ingest 흐름
│   ├── product-family.md    # 제품군 계보 — 키트 1세대에서 통합제어기까지 (v1.3)
│   ├── server-migration.md  # 레거시 서버에서 Rust 포털로 — 옮기는 중인 서버 (v1.3)
│   └── assets/automation/   # HMI 자동 탭 화면 (실기 프레임버퍼 캡처)
└── firmware/
    └── README.md            # 펌웨어 컴포넌트 요약 (master/slave/p4)
```

---

## 어디부터 읽으면 좋을까

**블로그 서사부터** — [blog-post.md](blog-post.md) 는 왜 표준부터 봤는지 → 프로토콜 기초 →
센서/구동기 구현 → 검증에서 깨진 것들 → 삽질 로그 → 검증 이후 편의성 강화까지 시간순서로
읽히도록 씀. 특정 부분만 궁금하면 아래 문서로 바로:

| 관심사 | 문서 |
|---|---|
| 전체 그림 (하드웨어 + 서버 + 데이터) | [docs/architecture.md](docs/architecture.md) |
| KS X 3267 준수 어떻게 검증했나 | [docs/verification.md](docs/verification.md) |
| 검증을 통과한 뒤에 무엇이 깨졌나 | [docs/field-lessons.md](docs/field-lessons.md) |
| 센서·스케줄로 구동기를 자동 제어 | [docs/automation.md](docs/automation.md) |
| 통신 출력이 없는 측정기를 노드로 | [docs/ec-terminal-sniffer.md](docs/ec-terminal-sniffer.md) |
| 슬레이브 자동 배정 (사설 확장) | [docs/discovery.md](docs/discovery.md) |
| KS X 3286 vendor 노드 통합 | [docs/vendor-spec.md](docs/vendor-spec.md) |
| 검증 이후 운영 편의성 UI | [docs/operations.md](docs/operations.md) |
| 스택 선택 근거 (ADR) | [docs/stack-decisions.md](docs/stack-decisions.md) |
| MQTT topic 스키마·payload | [docs/mqtt-topics.md](docs/mqtt-topics.md) |
| 이 제어기 앞뒤에 어떤 장치가 있었나 | [docs/product-family.md](docs/product-family.md) |
| 옛 서버와 새 서버는 어떻게 같이 도나 | [docs/server-migration.md](docs/server-migration.md) |
| 펌웨어 컴포넌트 구조 · 빌드 | [firmware/README.md](firmware/README.md) |

---

## 스택 결정 요약

| 계층 | 선택 | 이유 |
|---|---|---|
| RS485 프로토콜 | KS X 3267 Modbus RTU (9600 bps) | 표준 준수 → 이기종 노드 상호운용 (KS X 3286 vendor 노드까지) |
| Master MCU | ESP32-S3 | 여유 flash·PSRAM + Wi-Fi + UART 다중 (RS485 2 bus + HMI + monitor) |
| Slave MCU | ESP32-S3 (초기 ESP32-C3) | 마스터 회로 재사용 — 회로·펌웨어·도구 단일화 (ADR-009). C3 노드는 legacy 유지 |
| HMI | ESP32-P4 + LVGL | 800×1280 MIPI DSI 지원 · LVGL 안정 · UART 로 master 와 링크 |
| 자동 제어 | 마스터 펌웨어의 규칙 엔진 | 네트워크·HMI 없이도 동작. HMI 는 상태 없는 편집기 (ADR-010) |
| 로컬 이력 | 플래시 raw 파티션 링 + SD 반출 | 1분 × 30일, 파일시스템 없음. SD 는 꺼내 가는 통로로만 (ADR-011) |
| Backend | Rust (axum) + sqlx | 단일 바이너리·async·정적 타입·MQTT+WS+HTTP 동시 · fault-tolerant |
| DB | PostgreSQL + TimescaleDB | 센서 시계열 hypertable + compression + continuous aggregate |
| Frontend | SvelteKit (adapter-static) | 정적 파일 배포 (nginx 서빙) + reactive · 소규모 팀 유지 부담 최소 |
| 배포 | Docker (host network) + nginx | reverse proxy · TLS · static + api + WS + MediaMTX WHEP 통합 |

---

## 이 저장소의 성격

이 저장소는 **참조·인용 목적**입니다. Clone 해서 그대로 돌리는 튜토리얼이 아닙니다:

- 실 firmware 빌드는 별도 사설 저장소에 있음 (독자가 재현하려면 실 하드웨어 + KS X 인증 노드 필요)
- 서버 코드는 발췌만 (실 배포 좌표·자격증명·secret 은 포함하지 않음)
- 데이터베이스/MQTT topic 예시는 스키마 수준만

원본 사설 저장소는 활발히 개발 중이며, 이 저장소는 **블로그 발행 시점의 스냅샷**입니다. 이후
갱신이 있으면 태그 (`v1.x-blog`) 로 별도 스냅샷을 남깁니다.

| 태그 | 시점 | 내용 |
|---|---|---|
| `v1.0-blog` | 2026-07 | 블로그 발행 — 구현과 전수 검증 |
| `v1.1-blog` | 2026-07 | 운영 편의성 · ADR · MQTT topic 문서 신설 |
| `v1.2-blog` | 2026-12 | 검증 이후의 교훈 · 자동 제어 · EC 측정기 스니핑 · 펌웨어 현황 (그 사이 쌓인 HMI·감사 반영·ADR-009 포함) |
| `v1.3-blog` | 2026-12 | 제품군 계보 · 레거시 서버에서 Rust 포털로 |

---

## 인용

블로그·논문·기술문서에서 이 저장소를 인용하려면 아래처럼:

```
SerialLink — KS X 3267 스마트팜 통합 제어기 (2026).
https://github.com/yeyebee/seriallink-showcase (tag: v1.3-blog)
```

---

## 라이선스

[MIT](LICENSE). 개발 프로젝트.
