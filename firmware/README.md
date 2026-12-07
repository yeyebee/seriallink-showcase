# firmware/ — 컴포넌트 요약

KS X 3267 표준 스마트팜 통합 제어기의 펌웨어 구조 요약. 실 소스는 사설 저장소에 있고,
이 문서는 아키텍처 이해용 발췌입니다.

> **v1.2 (2026-12) 갱신.** 노드가 ESP32-S3 로 통합된 뒤의 현황을 [아래 "2026 하반기 현황"](#2026-하반기-현황-v12) 에 모았습니다.
> 그 위쪽은 C3 세대 기준의 원래 서술이며, 바뀐 곳에는 표시를 붙였습니다.

## 구조

```
firmware/
├── components/
│   └── ks_protocol/             # 공유 component (ks_protocol.h + ks_codec.h/.c)
├── p4/                          # HMI: JC-ESP32P4-M3 (LVGL, MIPI DSI 800×1280)
├── master/                      # Master 컨트롤러 (RS485, ESP32-S3)
├── slave-base/                  # 슬레이브 공유 source pool ★
├── slave-c3-sensor/             # ESP32-C3 sensor 노드 (slave-base symlink) — legacy
├── slave-c3-act/                # ESP32-C3 actuator 노드 (slave-base symlink) — legacy
└── slave-s3-sensor/             # 현행 노드: ESP32-S3, 센서·구동기 겸용 (kind 로 선택, ADR-009)
```

### components/ks_protocol/

KS X 3267 프로토콜 정의 + Modbus RTU codec. `master/` 와 `slave-base/` 가 같은 source 참조 → drift 방지.

초기에는 두 곳에 복사본을 두었다가 주석 등이 어긋나기 시작해 (md5 불일치 발견) component 로 추출해 source-of-truth 1곳으로 통일.

### slave-base 의 역할 (symlink pool)

`slave-base/main/` 상 17개 source (`ks_protocol.h`, `ks_codec.c`, `ks_actuator_node.c` 등) 가 공유 pool.
`slave-c3-{sensor,act}/main/` 상 동일 이름 파일들은 **symlink** 로 `../../slave-base/main/*` 를 가리킴.
variant 별로 `sdkconfig.defaults` (핀맵) + `CMakeLists.txt` 만 별도 보유.

빌드 시 변형 디렉토리에서 `idf.py build` 하면 symlink 따라 slave-base 의 source 를 사용.

## Master-driven per-port discovery

Slave addr 을 컴파일 타임에 하드코딩하지 않고, **master 가 신 PCB 의 discovery GPIO (GPIO1~5)
를 순차 activate 하며 각 port 에 응답한 slave 에 addr 을 배정**. 물리 포트 번호 = slave addr =
UI CH 번호 로 자동 매핑.

- **표준 준수**: KS X 3267 §5.1 상 addr 부여 방식은 자유. §4.1 유니캐스트, §4.3.3 word-LE,
  §6.1 초기화 시퀀스, 부속서 A 디폴트 맵 모두 준수. 회사코드 = 0.
- **3-tier fallback** (슬레이브 부팅 시): (1) NVS 저장 addr > (2) Kconfig `KSNODE_SLAVE_ADDR ≠ 0` fixed > (3) unassigned + discovery 대기
- **Master toggle**: `CONFIG_SFC_DISCOVERY_ENABLED=n` 으로 discovery 완전 우회 → 하드코딩 registry 만 사용 (외부 slave 조합·마스터 표준시험 시)
- **교차 호환**: slave fixed addr flash → 외부 표준 마스터가 부속서 A 로 통신 가능

상세: [`../docs/discovery.md`](../docs/discovery.md)

## KS X 3286 vendor spec 통합

회사코드 non-zero 노드 감지 시 embedded spec table 조회 → register map 계산 → `custom_map` 경로 poll.

- `ks_x_3286.[ch]` — item keyword size table + spec 배열 (`k_specs[]` 시연용)
- `node_registry` 상 `ks3286_find_node_spec(company, product)` → `ks3286_calc_map()` → `custom_map` 저장
- `poller` 상 `custom_map.valid` 이면 `poll_custom_map_node` 로 분기

상세: [`../docs/vendor-spec.md`](../docs/vendor-spec.md)

## Actuator downstream — 외부 NPN modbus relay module (R421 계열)

Actuator slave (`slave-c3-act/`) 는 KS X 3267 채널 상태를 실 relay 로 out 하기 위해 **downstream Modbus master** 로 외부 NPN relay module 을 write. 두 축 완전 분리:

| 축 | 프로토콜 | 성격 |
|---|---|---|
| Master ↔ Slave (upstream) | **KS X 3267 표준 준수** — default map (cmd reg 503+i*4, status reg 203+i*4), 회사코드=0 | 표준 그대로. 외부 표준 마스터/시험소도 호환. |
| Slave → NPN relay module (downstream) | **R421 계열 관례 하드코딩** — FC=06, reg=ch(1-based), value 0x0100 ON / 0x0200 OFF | 완제품 내부 취급. 다른 브랜드 NPN 이면 재작성. |

**활성 조건**: `CONFIG_KSNODE_TYPE_ACTUATOR=y` + `CONFIG_KSNODE_EXT_MASTER_ENABLE=y` + `CONFIG_KSNODE_NPN_RELAY_ADDR=<addr>`. RS485-2 (g4/5/6) 로 NPN A/B 결선.

> **S3 노드에서는 달라졌다 (v1.2).** downstream 을 esp-modbus 마스터가 아니라 raw UART 드라이버로 보낸다 — 아래 [`act` 프로파일](#act--구동기-노드-npn-릴레이-raw-uart) 참조.

**Hook**: `ks_actuator_node.c` 상 채널 state 변경 2곳 (새 cmd + TIMED 종료) 에서 `ext_master_write_single(addr, ch, value)` 호출. NPN 응답 로그: `→ NPN addr=1 reg=0x0004 val=0x0100 (ON): ESP_OK`.

**다른 모델 대응**: FC/register/value 매핑 모델별로 다름 (일부는 FC=05 coil, ON=0xFF00). hook 부분만 재작성. Kconfig `KSNODE_NPN_MODEL` 로 select 옵션 확장 여지.

## slave-c3-sensor 의 sensor kind 분리

한 firmware 소스로 여러 종의 센서 slave (CO2 / EC / soil / dummy / vendor) 를 다루기 위해 **kind 별 `sdkconfig.defaults.<kind>` 파일 + Kconfig choice group 강제** 방식 사용.

```
slave-c3-sensor/
├─ sdkconfig.defaults           # kind-neutral 공통 base
├─ sdkconfig.defaults.dummy     # NONE — 19채널 dummy (KS X 검증용)
├─ sdkconfig.defaults.co2       # SCD41 I2C            (S3 세대: NDIR CO2 모듈, I2C)
├─ sdkconfig.defaults.ec        # SoilA RS485          (S3 세대: 기본 = 측정기 I2C 스니퍼, RS485 는 옵션)
├─ sdkconfig.defaults.soil      # 토양함수율 (RS485, 4800 baud)
├─ sdkconfig.defaults.vendor    # KS X 3286 vendor 시연 (회사=0xABCD/제품=0x0001)
└─ scripts/flash-slave.sh       # kind + port + addr wrapper
```

- **Kconfig choice `KSNODE_SENSOR_KIND`** 로 한 slave 는 한 kind 만 (여러 driver 동시 활성 금지).
  각 driver enable 옵션은 `def_bool y if KSNODE_SENSOR_KIND_XX` 로 자동 파생.
- **`SLAVE_ADDR` 은 script command-line arg 로 override** — 같은 kind 여러 slave 를 다른 addr 로
  flash 시 sdkconfig 파일 수정 불필요.

## rapid click 파이프라인 (HMI 씹힘/회색화 근절)

사용자 HMI 화면에서 SW 카드 12 개 rapid click (~100 ms 간격) 시나리오 실측
fix. 상세는 [`../docs/architecture.md`](../docs/architecture.md) §4.4.1.

- **Master `link_p4.c`** — 2 단 offload
  - `rx_task`: parse + `xQueueSend(cmd_queue)` **µs 단위 nonblocking**
  - `cmd_task` (신규): cmd_queue dequeue → `mb_master_write_multiple` 순차
  - `kick_task` (신규): kick_queue dequeue → 30 ms drain dedup →
    `poller_kick_one` + `send_node_snapshot`
  - **주의**: 새 task stack 은 6 KiB 이상 필수. 3 KiB 로 잡으면
    `send_node_snapshot` 실행 시 `vApplicationStackOverflowHook` panic →
    reboot loop → click drop 사고.
- **HMI `link_smartfarm.c`** — UART `tx_buf 0 → 4 KiB` (기존 blocking write 로
  LVGL touch dispatch 지연 → 씹힘)
- **HMI `ui_app.c`** — `pending_until_ms 2 s → 6 s` (snap 주기 5 s + 마진),
  partial-fail 안전 gate 3 건 (last_update_ms 선갱신 / stale render skip /
  build_card rollback)
- **Slave `ks_actuator_node.c`** — actuator_task tick `1 s → 200 ms` +
  ms_accum 으로 TIMED remain 초 단위 유지 (rapid cmd 감지 지연 완화)

## 빌드 / 플래시 (참고)

### ESP-IDF 환경
```bash
source ~/esp/esp-idf/export.sh
```

### 각 컴포넌트

| 컴포넌트 | target | 명령 |
|---|---|---|
| `p4/` | esp32p4 | `cd p4 && idf.py -p <PORT> flash` |
| `master/` | esp32s3 | `cd master && idf.py -p <PORT> flash` (BOOT 홀드 필요) |
| `slave-c3-sensor/` | esp32c3 | `cd slave-c3-sensor && scripts/flash-slave.sh <kind> <PORT> [addr]` |
| `slave-c3-act/` | esp32c3 | `cd slave-c3-act && idf.py -p <PORT> flash` |
| `slave-s3-sensor/` | esp32s3 | `scripts/flash-slave.ps1 -Kind <kind> -Port <PORT> -Addr <n>` (산출물 검사 포함) |

### 슬레이브 핀맵

| 변형 | 외부 모듈 핀 | controller comm 핀 |
|---|---|---|
| `slave-c3-sensor/` | IO4/5/6 | IO0/1/10 |
| `slave-c3-act/` | IO4/5/6 | IO0/1/10 |

### RS485 baud

**9600 bps** (KS X 3267 §4.1 표준 기본). master 와 모든 slave 가 일치.
초기 실험에서 38400 도 동작했으나 마진 위해 9600 채택 — 이 결정 이력은
[블로그 §12.5](../blog-post.md) 참조.

---

## 2026 하반기 현황 (v1.2)

### 노드는 한 프로젝트, kind 로 고른다

ADR-009 이후 새 노드는 전부 `slave-s3-sensor/` 에서 나온다. 이름은 sensor 지만 구동기 노드도 여기서 굽는다.
기판은 마스터와 같은 회로이고, 무엇이 되는지는 **빌드 프로파일(kind)** 이 정한다.

| kind | 노드 종류 | 달리는 것 | 비고 |
|---|---|---|---|
| `co2` | 센서 | NDIR CO2 (I2C) | 자동 보정(ABC) 끔 · 영점 붙들기 · 구간 보정 |
| `ec` | 센서 | EC 측정기 (I2C 수동 스니핑) | 기본 백엔드. RS485 EC 센서는 옵션 — [ec-terminal-sniffer.md](../docs/ec-terminal-sniffer.md) |
| `soil` | 센서 | 토양 함수율 (RS485) | 보정·필터 없음, 못 찾으면 주기적 재스캔 |
| `demo` | 센서 | 온습도 · CO2 · 조도 · EC · pH 중 **꽂힌 것만** | 전시·교육용 |
| `act` | 구동기 | NPN 16채널 릴레이 모듈 (RS485) | 스위치 16채널 |
| `dummy` / `vendor` | 센서 | 없음 (검증·시연용) | v1.0 과 같음 |

공통 규약은 kind 와 무관하게 같다: 부속서 A 디폴트 맵, 채널 수, 워드 순서, 장치코드 0 = 미부착.
센서가 어느 슬롯에 올라가는지도 고정이다 (CO2 는 CO2 슬롯, EC 는 EC 슬롯). 제어기는 kind 를 모른다.

### 플래시 스크립트는 산출물을 검사한다

`flash-slave.ps1` 은 인자를 믿지 않는다. 빌드가 끝나면 생성된 설정 헤더를 읽어 **실제로 무엇이 구워지는지** 확인하고, 어긋나면 굽지 않는다.

- kind 에 맞는 드라이버·보정 심볼이 들어 있는가
- 함께 쓰면 안 되는 옵션이 섞이지 않았는가 (예: 스니퍼 백엔드 + 앵커 보정)
- 환산 상수·핀·주소를 마지막에 한 줄로 출력

현장에서는 값을 관측하며 조정할 수 없고 굽는 것만 가능하다는 전제로 운영한다. 그래서 설정은 전부 빌드 기본값이고, 그 기본값이 맞는지를 스크립트가 본다.

### `demo` — 꽂힌 것만 실장

부팅 때 한 번 탐지한다. I2C 는 주소 응답으로, RS485 EC 는 첫 응답으로, pH 는 ADC 핀의 전압 거동으로.
찾은 센서만 부속서 A 슬롯에 장치코드를 올리고, 나머지 슬롯은 0 으로 둔다. **더미 값은 내지 않는다.**

- 장치코드 표는 부팅 때 굳는다. 켠 뒤에 뺀 센서는 그 슬롯이 ERROR 로 남고, 새로 꽂은 센서는 노드 재부팅 + 제어기 재스캔 뒤에 보인다.
- pH 는 아날로그 출력을 ADC 로 직접 읽는다. 떠 있는 핀과 보드가 구동하는 핀은 내부 풀다운을 걸었다 떼어 전압이 따라 움직이는지로 가른다.
  표본이 포화되거나 크게 흔들리면(전극이 공기 중이거나 접지가 공통이 아닐 때) 평균을 내지 않고 **채널을 ERROR 로** 둔다.
  처음 빌드는 그 흔들림을 평균해 그럴듯한 pH 를 READY 로 냈다.
- 고장난 I2C 모듈 하나가 버스를 눌러 멀쩡한 다른 센서까지 READY ↔ ERROR 를 오가게 한 적이 있다. 부팅 로그에 핀 레벨과 스캔 응답을 찍어 둔다.

### `act` — 구동기 노드, NPN 릴레이 raw UART

위쪽 "Actuator downstream" 의 두 축 분리(upstream 은 표준, downstream 은 모듈 관례)는 그대로다. 구현이 바뀌었다.

- 이 기판·IDF 조합에서 esp-modbus 마스터가 핸들을 만들지 못해 선에 아무것도 나가지 않았다.
  RS485 EC 센서 드라이버와 같은 **raw UART half-duplex** 로 FC06 을 직접 만든다. 정상 응답은 요청의 에코다.
- 쓰기에 실패하면 그 채널 상태를 벤더 오류 코드로 올린다. 제어기 화면에서 "명령은 갔는데 릴레이가 안 받았다" 가 보인다.
- 보레이트·주소는 **고정값**이다. 부팅마다 스캔하지 않는다. 스캔은 따로 둔 진단 빌드가 한다
  (응답이 올 때까지 보레이트 × 주소를 돌고, 잡히면 LED·부저·릴레이 한 번 클릭).

모듈이 응답하지 않던 날의 원인은 둘이 겹쳐 있었다. 첫 모듈이 불량이었고, 교체한 뒤에는 A/B 극성이 반대였다.
수신 핀의 유휴 레벨이 정상이어도 극성의 증거는 아니다. **응답이 0 바이트면 A/B 부터 바꿔 본다.** 1분이면 된다.

### HMI — 칩 리비전과 패널이 빌드를 가른다

같은 모델명의 P4 보드라도 **칩 리비전(1.x / 3.x)** 과 **패널 버전**이 다르면 이미지가 호환되지 않는다.
3.x 보드는 1.x 용 이미지로 부팅하지 않고, 패널은 초기화 테이블과 DSI 타이밍이 다르다.

- 리비전별 `sdkconfig` 를 따로 두고, 패널은 빌드 옵션으로 고른다.
- 구운 이미지는 지문(sha256 앞자리)으로 기록한다. 같은 소스라도 다시 빌드하면 지문이 달라지므로 **구운 바이너리 자체를 보관**한다.
- 화면 캡처가 필요할 때는 프레임버퍼를 콘솔로 내보내는 임시 빌드를 앱 영역에만 올렸다가 되돌린다 (매뉴얼·이 저장소의 스크린샷이 그렇게 나왔다).

### 시각

마스터 기판에는 RTC 가 없고 HMI 기판에 있다. 시각원은 HMI 의 RTC 하나로 통일했다 ([field-lessons.md](../docs/field-lessons.md) §10).

- RTC 가 무효(전압 저하 플래그)면 시각을 지어내지 않고 무효로 보고한다.
- 전시용 빌드만 예외로, **굽는 순간의 PC 시각**을 플래시의 정해진 자리에 써 두고 부팅 때 RTC 가 무효이거나 그보다 오래됐으면 그 값으로 맞춘다.
  빌드 시각을 쓰면 빌드에서 플래시까지의 지연만큼 늦는다.

### 마스터에 더해진 것

| 모듈 | 하는 일 | 문서 |
|---|---|---|
| `auto_rules.h` · `auto_ctrl.c` | 자동 제어 규칙 엔진 (순수 C 판정 + 1초 태스크) | [automation.md](../docs/automation.md) |
| `hist_store.c` | 1분 × 30일 이력, 플래시 raw 파티션 링 | [field-lessons.md](../docs/field-lessons.md) §10 |
| `sd_export.c` | 이력·전이 기록을 SD 카드에 CSV 로 반출 | 〃 |
| `controller.c` | 명령 프레임 생성의 **유일한** 경로. 노드 종류를 보고 주소를 정하거나 거부 | [field-lessons.md](../docs/field-lessons.md) §2 |

### 호스트 테스트

판정·환산·디코드처럼 하드웨어와 무관한 로직은 **순수 C 헤더**로 떼어, 펌웨어와 호스트 테스트가 같은 파일을 컴파일한다.

| 대상 | 호스트에서 보는 것 |
|---|---|
| 자동 제어 규칙 | 히스테리시스 · 최소 ON/OFF · 스케줄(자정 넘김) · 펄스 · 우선순위 병합 · 저장 형식 이행 |
| EC 스니퍼 | I2C 프레임 디코드 · 사이클 조립 · 극성 쌍 평균 · 환산식 · 실물 점 재현 |
| 이력 저장 | NOR 플래시 동작을 흉내 낸 가짜 파티션 위에서 40일 + 재부팅·크래시·한 바퀴 넘김 |
| 센서 보정 (CO2 · EC · pH · 조도) | 단조성 · 경계 연속성 · 0 입력 → 0 출력 · 실측 점 재현 |

실기로는 30일을 기다려야 보이는 결함, 실기로는 "가끔" 으로만 보이는 결함이 여기서 먼저 잡혔다.
