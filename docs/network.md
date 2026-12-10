# Network — 3 단 fallback 과 원격 접속

현장 장비가 어떤 네트워크에 놓이든 운영자 화면에 닿는 경로를 하나 이상 유지하는 계층이다.
이더넷, 저장된 Wi-Fi, 자체 AP 의 순서로 경로를 고르고, 운영 중 유선이 빠지면 재부팅 없이
다시 고른다. 원격지에서는 터널을 거쳐 같은 화면과 SSH 에 닿는다.

- 원 저장소 대응: `infra/jetson/network_fallback.sh`, `nm-dispatcher-fallback.sh`,
  `ap_mode_setup.sh`, `systemd/bd-network-fallback.service`, `apps/api/src/bd_api/routes/wifi.py`.

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 경로 우선순위 | 이더넷 → 저장된 Wi-Fi 프로필 → AP 모드 |
| 결정 시점 | 부팅 시 1 회 (systemd oneshot), 이더넷 down 이벤트마다 재실행 (NetworkManager dispatcher) |
| 네트워크 관리자 | NetworkManager. 모든 조작은 `nmcli` 로 한다 |
| 무선 칩 제약 | STA 와 AP 를 동시에 쓰지 못한다 (M.2 RTL8822CE 계열). Wi-Fi client 와 AP 는 상호 배타 상태다 |
| AP 모드 주소 | `192.168.42.1/24`, 대시보드는 `http://192.168.42.1:8080` |
| 타임아웃 | LAN 링크 대기 5 s, 프로필당 연결 대기 30 s, 유닛 전체 120 s |
| 운영자 조작 | 대시보드 Wi-Fi 패널 (`/api/system/wifi/*`) |
| 원격 접속 | outbound 전용 터널. HTTP(대시보드)와 SSH 두 ingress |

어느 상태에서도 장치 내부 서비스(`bd-*` 컨테이너, 키오스크 화면)는 `localhost` 로 계속
동작한다. fallback 이 정하는 것은 **바깥에서 들어오는 경로**뿐이다.

## 2. 구성 요소

| 구성 요소 | 위치 | 역할 |
|---|---|---|
| `bd-network-fallback.service` | systemd, `Type=oneshot` | 부팅 시 결정 절차를 1 회 실행. `Before=birddetect.service` |
| `network_fallback.sh` | `/opt/birddetect/infra/jetson/` | 결정 절차 본체. 항상 exit 0 |
| dispatcher 훅 | `/etc/NetworkManager/dispatcher.d/50-birddetect-fallback` | 이더넷 down 이벤트에서 결정 절차를 다시 실행 |
| `ap_mode_setup.sh` | 같은 디렉터리 | NetworkManager 프로필 `bd-ap` 를 만들어 올린다 |
| Wi-Fi 패널 API | `bd-api` 컨테이너 | 스캔, 프로필 등록·삭제, 전환, 상태 조회 |
| 터널 커넥터 | 호스트 systemd 서비스 | 터널 엣지로 outbound 연결을 유지 |

설정값은 호스트의 `/etc/birddetect.env` 에서 읽는다. 저장소에는 값이 없다.

| 변수 | 기본값 | 의미 |
|---|---|---|
| `BD_NETWORK_LAN_WAIT_SEC` | 5 | LAN 링크 대기 시간 |
| `BD_NETWORK_WIFI_WAIT_SEC` | 30 | 프로필 하나의 연결 대기, autoconnect 대기 |
| `BD_AP_SSID`, `BD_AP_PASSWORD` | 환경 파일에서 지정 | AP 자격증명. 암호는 8 자 이상 (WPA-PSK) |
| `BD_WIFI_KNOWN_SSIDS` | 빈 값 | 보조 SSID 목록. 저장 프로필 순회 뒤에만 쓴다 |

## 3. 상태 기계

```mermaid
stateDiagram-v2
    state "LAN 링크 확인" as LanProbe
    state "이더넷" as Lan
    state "Wi-Fi 상태 확인" as WifiProbe
    state "저장 프로필 순회" as ProfileScan
    state "Wi-Fi client" as WifiClient
    state "AP 모드" as ApMode
    state "전환 중" as Switching
    state "로컬 전용" as LocalOnly

    [*] --> LanProbe
    LanProbe --> Lan: 물리 이더넷 operstate up
    LanProbe --> WifiProbe: 5 s 경과
    WifiProbe --> WifiClient: 이미 연결됨 또는 autoconnect 완료
    WifiProbe --> ProfileScan: 연결 없음
    WifiProbe --> LocalOnly: Wi-Fi 인터페이스 없음
    ProfileScan --> WifiClient: 프로필 up 성공
    ProfileScan --> ApMode: 전부 실패
    ProfileScan --> LocalOnly: AP 암호 미설정 또는 8자 미만
    Lan --> LanProbe: 이더넷 down 이벤트 후 2 s
    ApMode --> Switching: 패널 연결 요청
    WifiClient --> Switching: 패널 연결 요청
    Switching --> WifiClient: 프로필 up 성공
    Switching --> ApMode: up 실패, AP 프로필 재기동
```

| 전이 | 조건 | 시간 상한 |
|---|---|---|
| LAN 링크 확인 → 이더넷 | 관리 대상 물리 이더넷 중 하나의 `operstate` 가 `up` | 1 s 간격 5 회 |
| Wi-Fi 상태 확인 → Wi-Fi client | NetworkManager 의 autoconnect 가 이미 연결했거나 연결 중이던 것이 완료 | 30 s |
| 저장 프로필 순회 → Wi-Fi client | `nmcli connection up id <프로필>` 성공 | 프로필당 30 s |
| 저장 프로필 순회 → AP 모드 | 저장 프로필과 보조 목록이 전부 실패 | — |
| 이더넷 → LAN 링크 확인 | dispatcher 가 이더넷 `down` 또는 `pre-down` 을 받고 `bd-ap` 가 활성이 아님 | 이벤트 후 2 s |
| AP 모드, Wi-Fi client → 전환 중 | `POST /api/system/wifi/apply` | — |
| 전환 중 → Wi-Fi client | 대상 프로필 up 성공 | 45 s |
| 전환 중 → AP 모드 | 대상 프로필 up 실패. `bd-ap` 를 다시 올린다 | 15 s |

불변식은 둘이다.

- **결정 절차는 실패로 끝나지 않는다.** 모든 분기가 exit 0 이므로 `birddetect.service` 의
  기동을 막지 않는다. 경로를 하나도 잡지 못한 경우가 "로컬 전용" 상태이고, 이때도 키오스크
  화면은 동작한다.
- **전환 요청은 접속 경로를 0 개로 남기지 않는다.** 대상 연결이 실패하면 AP 로 되돌아간다.

범위: dispatcher 는 이더넷 down 만 다룬다. AP 모드에서 벗어나는 전이는 패널의 "연결"과
재부팅(결정 절차 재실행) 둘이다.

## 4. 부팅 결정 절차

```ini
# bd-network-fallback.service (발췌)
[Unit]
After=NetworkManager.service
Before=birddetect.service network-online.target
Wants=NetworkManager.service
DefaultDependencies=no

[Service]
Type=oneshot
RemainAfterExit=yes
EnvironmentFile=-/etc/birddetect.env
ExecStart=/usr/bin/bash /opt/birddetect/infra/jetson/network_fallback.sh
TimeoutStartSec=120
```

`Before=birddetect.service` 로 컨테이너 스택이 뜨기 전에 경로 결정을 끝낸다. 절차는 다음
순서다.

1. **LAN 링크 확인.** 1 s 간격으로 최대 5 회, 물리 이더넷의 `operstate` 를 읽는다.
2. **Wi-Fi 인터페이스 확인.** 없으면 AP 도 만들 수 없으므로 여기서 끝낸다.
3. **autoconnect 존중.** Wi-Fi 가 이미 `connected` 이면 그대로 쓴다. 연결 중
   (`connecting`, `config`, `ip-config`, `ip-check`, `secondaries`)이면 끼어들지 않고 최대
   30 s 기다린다.
4. **저장 프로필 순회.** autoconnect 가 켜진 Wi-Fi 프로필을 마지막 연결 시각 내림차순으로
   하나씩 올린다. `bd-ap` 는 제외한다.
5. **보조 목록.** `BD_WIFI_KNOWN_SSIDS` 중 4 에서 시도하지 않은 것만 올린다.
6. **재확인.** 순회 도중 autoconnect 가 붙었으면 그 연결을 쓴다.
7. **AP 모드.** 암호가 8 자 이상일 때만 `ap_mode_setup.sh` 를 실행한다.

LAN 판정은 인터페이스 종류만으로 하지 않는다. `nmcli` 는 컨테이너의 veth, 브리지, USB
gadget 도 `ethernet` 으로 보고하고, veth 는 케이블과 무관하게 항상 up 이다. 그래서 관리 대상이
아닌 것과 가상 인터페이스를 이름 접두사로 걸러 낸 뒤 링크 상태를 읽는다.

```bash
# network_fallback.sh (발췌)
_check_lan_up() {
  for iface in $(nmcli -t -f DEVICE,TYPE,STATE device | \
                  awk -F: '$2=="ethernet" && $3!="unmanaged" && \
                           $1!~/^(veth|docker|br-|l4tbr|usb)/ {print $1}'); do
    state=$(cat "/sys/class/net/${iface}/operstate" 2>/dev/null || echo "unknown")
    if [[ "${state}" == "up" ]]; then
      return 0
    fi
  done
  return 1
}

# 저장 프로필 — 마지막 연결 시각(TIMESTAMP) 내림차순
nmcli -t -f NAME,TYPE,AUTOCONNECT,TIMESTAMP connection show | \
  awk -F: '$2=="802-11-wireless" && $3=="yes"{print $4 ":" $1}' | \
  sort -t: -k1,1nr | cut -d: -f2-
```

Wi-Fi 설정의 원천은 NetworkManager 의 저장 프로필 하나다. 대시보드에서 등록한 프로필이
곧 부팅 경로의 후보가 되고, `TIMESTAMP` 는 NetworkManager 가 연결에 성공할 때마다 갱신하므로
"마지막에 쓰던 Wi-Fi" 가 먼저 시도된다. 패널은 모든 프로필을 같은 autoconnect 우선순위(0)로
등록한다. 우선순위가 같아야 마지막 연결 순서가 선택 기준이 된다.

## 5. 런타임 감시 — NetworkManager dispatcher

부팅 유닛은 oneshot 이라 한 번만 돈다. 운영 중의 유선 이탈은 dispatcher 훅이 받는다.
NetworkManager 는 인터페이스 이벤트마다 훅을 `<인터페이스> <액션>` 인자로 호출한다.

```bash
# 50-birddetect-fallback (발췌)
IFACE="${1:-}"; ACTION="${2:-}"

[[ "${IFACE}" =~ ^(eno|eth|enp|enx) ]] || exit 0          # 이더넷만
[[ "${IFACE}" =~ ^(docker|br-|veth|l4tbr) ]] && exit 0    # 브리지·가상 인터페이스 제외

case "${ACTION}" in
  down|pre-down)
    if nmcli -t -f NAME,DEVICE,STATE connection show --active 2>/dev/null \
        | grep -q "^bd-ap:"; then
      exit 0                                               # AP 가 이미 활성
    fi
    setsid bash -c "sleep 2 && /opt/birddetect/infra/jetson/network_fallback.sh" \
        >> /var/log/bd-fallback.log 2>&1 </dev/null &
    ;;
esac
exit 0
```

| 결정 | 근거 |
|---|---|
| 이더넷 접두사만 통과 | Wi-Fi 이벤트로 훅이 다시 불리면 결정 절차가 자기 자신을 유발한다 |
| 가상 인터페이스 제외 | veth 는 컨테이너가 재기동할 때마다 up/down 이벤트를 낸다 |
| `bd-ap` 활성 시 건너뜀 | AP 프로필은 삭제 후 재생성하므로, 다시 실행하면 접속해 있던 클라이언트가 끊긴다 |
| `setsid` 로 분리해 백그라운드 실행 | dispatcher 는 훅이 즉시 반환하기를 요구한다. 세션을 분리하면 호출자가 끝나도 절차가 완주한다 |
| 2 s 지연 | 연속으로 오는 이벤트가 가라앉은 뒤 한 번만 판정한다 |

훅 파일은 `root:root`, `0755` 로 설치한다. NetworkManager 는 world-writable 이거나 소유자가
맞지 않는 dispatcher 스크립트를 실행하지 않고 건너뛴다.

## 6. AP 모드 구성

`hostapd` 를 직접 띄우지 않고 NetworkManager 의 AP 프로필을 쓴다. `ipv4.method shared` 가
DHCP 서버(dnsmasq)와 NAT 규칙을 NetworkManager 관리 아래에 함께 올린다.

| 항목 | 값 |
|---|---|
| 프로필 이름 | `bd-ap` (`mode ap`, `autoconnect yes`) |
| 대역 | `bg` (2.4 GHz). 단말 호환성을 우선한다 |
| 보안 | WPA-PSK |
| 주소 | `192.168.42.1/24`, `ipv4.method shared` |
| 자격증명 | 환경 변수로만 전달한다 |

```bash
# ap_mode_setup.sh (발췌)
nmcli connection add type wifi ifname "${IFNAME}" con-name "${CON_NAME}" \
  autoconnect yes ssid "${SSID}" mode ap

nmcli connection modify "${CON_NAME}" \
  802-11-wireless.band "${BAND}" \
  802-11-wireless-security.key-mgmt wpa-psk \
  802-11-wireless-security.psk "${PASSWORD}" \
  ipv4.method shared \
  ipv4.addresses "${AP_IP}/24"

nmcli connection up "${CON_NAME}"
```

AP 가 활성인 동안 무선으로는 상위망에 나가지 못한다(칩 제약). 운영자는 휴대폰이나
노트북을 AP 에 붙여 대시보드를 열고, Wi-Fi 패널로 다음 경로를 지정한다.

## 7. 대시보드 Wi-Fi 패널

`bd-api` 컨테이너 안의 `nmcli` 가 호스트의 NetworkManager 를 D-Bus 로 조작한다. 이미지에
`network-manager` 패키지를 넣고, 호스트의 system bus 소켓과 NetworkManager 상태 디렉터리를
컨테이너에 bind mount 한다. 컨테이너의 네트워크는 기본 bridge 그대로 둔다.

| 엔드포인트 | 동작 |
|---|---|
| `GET /api/system/wifi/scan` | 능동 스캔(20 s 상한). 거부되면 캐시된 목록으로 응답하고 `rescanned=false` 와 안내문을 싣는다. SSID 중복 제거, 신호 세기 내림차순 |
| `GET /api/system/wifi/saved` | 저장된 Wi-Fi 프로필과 autoconnect 여부 |
| `POST /api/system/wifi/add` | 프로필을 **저장만** 한다. SSID 1~63 자, 암호 8~63 자 검증. 같은 이름은 교체 |
| `DELETE /api/system/wifi/{ssid}` | 프로필 삭제 |
| `POST /api/system/wifi/apply` | `bd-ap` 를 내리고 지정 프로필을 올린다. 실패하면 `bd-ap` 를 다시 올린다 |
| `GET /api/system/wifi/status` | 현재 연결 이름과 AP 모드 여부. 패널 머리말에 "연결: …" 또는 "AP 모드" 로 표시 |

등록과 연결을 분리한 것이 핵심이다. 패널의 주 용도는 AP 모드에서 새 Wi-Fi 를 알려 주는
일인데, 그때 무선은 AP 로 쓰이는 중이다. 등록이 곧 연결이면 등록하는 순간 운영자의 접속이
끊긴다. AP 모드이거나 직전 스캔 직후에는 NetworkManager 가 능동 스캔을 거부하므로 스캔은
캐시로 물러난다. `bd-ap` 는 예약 이름이라 등록과 전환 대상에서 거부한다.

```mermaid
sequenceDiagram
    participant UI as 브라우저
    participant API as bd-api
    participant NM as NetworkManager
    UI->>API: POST /api/system/wifi/apply
    API->>NM: connection down bd-ap
    Note over UI,NM: AP 로 붙어 있던 단말은 이 시점에 끊긴다
    API->>NM: connection up id 대상 프로필
    alt 45 s 안에 연결 성공
        NM-->>API: 성공
        API-->>UI: 200 ok
    else 실패
        API->>NM: connection up bd-ap
        API-->>UI: 400 연결 실패, AP 모드로 복귀
    end
```

`nmcli -t` 출력은 필드 안의 `:` 를 `\:` 로 내보내므로, 파서는 escape 되지 않은 `:` 에서만
자른다. 감사 로그가 필요한 배치를 위해 호스트 쪽 whitelist wrapper(`bd-nmcli-helper`,
허용 명령 `scan` `list` `status` `add` `delete` `up` `down`, 호출마다 syslog 기록)를 함께
둔다. 기본 경로는 D-Bus 직접 접근이다.

## 8. 원격 접속 구조

```mermaid
flowchart LR
    DEV["개발 PC"]
    HUB["외부 GPU 노드<br/>주기 백업"]
    WEB["원격 브라우저"]
    FIELD["현장 단말"]
    EDGE["터널 엣지"]
    subgraph JETSON["Jetson"]
        CONN["터널 커넥터<br/>systemd"]
        SSHD["sshd 22"]
        API["bd-api 8080"]
    end
    DEV -->|"SSH, 같은 LAN"| SSHD
    DEV -->|"SSH over 터널"| EDGE
    HUB -->|"SSH over 터널"| EDGE
    WEB -->|"HTTPS"| EDGE
    CONN ==>|"outbound 연결 유지"| EDGE
    CONN -->|"HTTP ingress"| API
    CONN -->|"SSH ingress"| SSHD
    FIELD -->|"같은 LAN 또는 AP 192.168.42.1"| API
```

| 채널 | 용도 | 성질 |
|---|---|---|
| LAN SSH | 같은 망에서의 개발과 배포. 기본 채널 | 지연이 낮다. 스택 재시작의 영향을 받지 않는다 |
| 터널 SSH | 원격지 관리, 외부 노드의 주기 백업 | Jetson 이 어느 망에 있든 같은 방법으로 닿는다 |
| 터널 HTTP | 원격 대시보드 | 요청 1 건 왕복이 약 1.1 s 로 측정됐다. 대시보드는 이 경로에서 동기화 스트림을 쓴다 ([`dashboard.md`](./dashboard.md)) |
| AP / LAN HTTP | 현장 단말 | 상위망 없이 동작한다 |

- **연결 방향.** 터널 커넥터가 Jetson 에서 바깥으로 연결을 열어 둔다. 인바운드 포트,
  공인 주소, 포트 포워딩이 필요 없고 NAT 뒤에서도 동작한다.
- **ingress.** HTTP 는 `localhost:8080`, SSH 는 `localhost:22` 로 넘긴다. 그 밖의 요청은 404 다.
- **SSH 인증.** 키 전용이다. 비밀번호 로그인과 keyboard-interactive 를 끈다. 터널 엣지의
  접근 정책(신원 인증, 세션 만료)을 한 층 더 둘 수 있다.
- **대시보드 인증.** 터널과 AP 로 들어온 요청은 PIN 게이트를 지난다
  ([`dashboard.md`](./dashboard.md) 인증 절).
- **배포 채널.** 이미지 빌드와 스택 재시작은 LAN SSH 로 한다
  ([`operations.md`](./operations.md)).

## 9. 타이밍 예산과 확인된 동작

| 구간 | 상한 |
|---|---|
| 부팅 → 이더넷 확정 | 5 s |
| 프로필 하나의 성공·실패 판정 | 30 s |
| 유선 이탈 → 결정 절차 시작 | 이벤트 후 2 s |
| 패널 전환 → 성공 또는 AP 복귀 | 45 s + 15 s |
| 부팅 유닛 전체 | 120 s (`TimeoutStartSec`) |

- 유선이 없는 현장에서 휴대폰 핫스팟을 상위망으로 써서 운영했다. 대시보드로 등록한
  프로필이 재부팅 뒤 첫 후보로 올라온다.
- 전환 실패 시의 AP 복귀는, 전환 명령을 접속 세션과 분리된 일회성 유닛으로 실행해
  로그로 확인했다.

## 관련 문서

- [`operations.md`](./operations.md) — systemd 유닛, 배포 채널, 생존 감시 계층
- [`dashboard.md`](./dashboard.md) — Wi-Fi 패널, 동기화 스트림, 인증
- [`architecture.md`](./architecture.md) — 프로세스 구성과 포트
- [`hardware.md`](./hardware.md) — 부품 구성
