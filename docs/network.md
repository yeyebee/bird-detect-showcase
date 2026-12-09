# 네트워크 fallback + Wi-Fi 관리

시연장의 네트워크는 예측할 수 없다. 유선 랜이 없어도, 되던 LAN 이 시연 도중 빠져도,
인터넷이 없어도 로컬 UI 는 살아 있어야 한다. Jetson Orin Nano 의 Wi-Fi 칩은 STA/AP 동시
모드를 지원하지 않아서 fallback 은 물리적으로 상호 배타적이다. 이 제약 위에서 다음의
3-tier fallback 과 LIVE 감지 훅을 갖췄다.

원 저장소 (private) 대응은 다음과 같다. 이 showcase 저장소에는 실제 스크립트가 없다.

- `infra/jetson/network_fallback.sh` — 부팅 시 우선순위 결정
- `infra/jetson/nm-dispatcher-fallback.sh` — LIVE LAN down 훅
- `infra/jetson/ap_mode_setup.sh` — AP 모드 활성 (NetworkManager `mode ap`)
- `infra/jetson/systemd/bd-network-fallback.service` — 부팅 시 1회 실행
- `docs/network_setup.md` — 배치·트러블슈팅 (private 저장소 안의 상세 절차)

---

## 요구사항

- **부팅 시**: LAN 이 있으면 LAN 을 쓰고, 없으면 저장된 Wi-Fi client 로 붙는다. 그것도
  없으면 AP 모드로 스스로 올라와, 운영자의 폰이나 노트북에서 UI 에 접근할 수 있어야 한다.
- **원격지 배포**: 개발자가 사무실에서 원격 SSH 로 접속한다. LAN 이 안정적일 때는 LAN
  SSH 를 쓰고, 그렇지 않거나 원격지에서는 Cloudflare tunnel 을 통해 접속한다.
- **LIVE 유선 뽑기 대응**: 시연 도중 LAN 케이블을 빼면 재부팅 없이 자동으로 무선으로
  전환한다.

## 3-tier fallback 흐름

```mermaid
flowchart TD
  BOOT["부팅 시작"]
  LAN["5초: LAN (이더넷) 링크 감지"]
  USELAN["LAN 사용, 종료"]
  WIFI["저장된 Wi-Fi 순회<br/>BD_WIFI_KNOWN_SSIDS 우선순위, 각 30초 timeout<br/>v1.1: 저장된 프로필을 마지막 연결 시각 순으로 먼저 시도"]
  AP["AP 모드 fallback<br/>(bd-ap connection)"]
  JOIN["운영자가 AP 의 SSID 에 접속"]
  UI["AP 주소의 8080 포트로 UI 사용"]
  REG["Wi-Fi 관리 패널에서 새 자격증명 등록"]
  CONN["저장된 프로필의 연결 클릭"]
  APOFF["AP 종료"]
  REJOIN["새 Wi-Fi 재접속"]
  BOOT --> LAN
  LAN -->|"있으면"| USELAN
  LAN --> WIFI
  WIFI -->|"모두 실패"| AP
  AP --> JOIN --> UI
  UI --> REG --> CONN --> APOFF --> REJOIN
```

AP 모드의 값은 다음과 같다.

```
SSID: <AP-SSID>          (env: BD_AP_SSID)
Pass: <AP-PASSWORD>       (env: BD_AP_PASSWORD, 8자+)
IP:   <edge-ap-ip>        (default 192.168.42.1)
```

운영자는 SSID `<AP-SSID>` 에 접속해 `http://<edge-ap-ip>:8080` 로 UI 를 쓴다. Wi-Fi 관리
패널에서 새 자격증명을 등록하고 저장된 프로필의 "연결" 을 누르면, AP 가 종료되고 새
Wi-Fi 로 다시 접속한다. v1.1 에서 바뀐 Wi-Fi 시도 순서는 아래 v1.1 절에 적었다.

### 하드웨어 제약 (반복 명시)

Jetson 의 Wi-Fi 칩 (예: M.2 RTL8822CE) 은 STA 와 AP 를 동시에 쓸 수 없다.
**AP 가 활성인 동안에는 Wi-Fi 로 인터넷을 쓸 수 없다.** LAN 이 fallback out 이다. 다만
AP 활성 중에도 로컬 서비스 (bd-*, kiosk) 는 계속 운영되므로 시연에는 문제가 없다.

---

## `bd-network-fallback.service` (부팅 시 1회)

```ini
[Unit]
Description=Bird Detect — 부팅 네트워크 fallback (LAN → Wi-Fi → AP)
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

- `Type=oneshot + RemainAfterExit=yes` — 부팅 시 1회 실행한 뒤 유닛을 활성 상태로
  유지한다.
- `Before=birddetect.service` — compose (bd-*) 가 기동하기 전에 네트워크 결정을 반드시
  끝낸다.
- 실패해도 의존 서비스를 막지 않는다. 이때는 오프라인 상태로 진입한다. AP 도 뜨지 못하면
  로컬 접속만 가능하다.

## NM dispatcher hook (LIVE LAN down 감지)

부팅 시 1회 실행하는 fallback 만으로는 LIVE LAN 뽑기 시나리오를 잡지 못한다. 시연 중에
유선을 빼도 Wi-Fi/AP 로 자동 전환되지 않아 재부팅해야 하는 문제가 있었다. 이 훅은
2026-07-13 에 새로 추가했다.

배치 경로는 `/etc/NetworkManager/dispatcher.d/50-birddetect-fallback` 이다 (root:root,
0755). NetworkManager 는 world-writable 스크립트를 조용히 거부하므로 이 권한이 필수다.

핵심 필터 로직은 다음과 같다.

```bash
IFACE="${1:-}"
ACTION="${2:-}"

# 이더넷 인터페이스만 대상
[[ "${IFACE}" =~ ^(eno|eth|enp|enx) ]] || exit 0
# 로컬 브릿지·가상 인터페이스 제외
[[ "${IFACE}" =~ ^(docker|br-|veth|l4tbr) ]] && exit 0

case "${ACTION}" in
  down|pre-down)
    # bd-ap 이 이미 activated 면 재실행 skip (접속된 폰 drop 방지).
    if nmcli -t -f NAME,DEVICE,STATE connection show --active 2>/dev/null \
        | grep -q "^bd-ap:"; then
      exit 0
    fi
    # NM dispatcher timeout 회피 — background + sleep.
    # nohup 대신 setsid 로 세션 분리: NM 프로세스 종료 후에도 계속 실행.
    setsid bash -c "sleep 2 && /opt/birddetect/infra/jetson/network_fallback.sh" \
        >> /var/log/bd-fallback.log 2>&1 </dev/null &
    ;;
esac
```

주요 결정:

- **이더넷만 대상으로 한다.** Wi-Fi 이벤트로 이 훅이 다시 호출되면 루프에 빠질 위험이
  있다. `eno/eth/enp/enx` prefix 만 허용한다.
- **veth/docker/br-/l4tbr blacklist.** Docker 컨테이너의 veth 는 컨테이너 통신용이라
  up/down 이 잦다. 걸러내지 않으면 컨테이너가 재기동할 때마다 fallback 이 다시 실행된다.
- **`bd-ap` 가 activated 이면 건너뛴다.** AP 를 다시 만들면 `ap_mode_setup.sh` 가
  `nmcli connection delete → add` 로 재시작하면서 접속해 있던 폰이 모두 끊긴다. LAN down
  이벤트가 실제 물리적 케이블 제거일 수 있지만, AP 가 활성 중이면 fallback 결과가 이미
  반영된 상태다.
- **background + setsid.** NM dispatcher 는 스크립트가 blocking 이면 자체 timeout 에
  걸리므로 즉시 return 해야 한다. `nohup` 대신 `setsid` 로 새 세션을 만든다. 그러면 NM
  프로세스가 종료해도 자식 프로세스는 살아남아 fallback 을 끝까지 실행한다.
- **2초 sleep.** NM 이벤트가 안정되기를 기다린다. 연속 dispatch 를 막기 위해서다.

---

## 회귀 스토리: veth 오판 (2026-07-13)

fallback.sh 의 `_check_lan_up` 은 처음에 이렇게 되어 있었다.

```bash
for iface in $(nmcli -t -f DEVICE,TYPE device | awk -F: '$2=="ethernet"{print $1}'); do
    state=$(cat "/sys/class/net/${iface}/operstate" 2>/dev/null || echo "unknown")
    [[ "${state}" == "up" ]] && return 0
done
```

**증상**: LAN 케이블을 뽑아도 Wi-Fi/AP 로 전환되지 않았다.

**원인**: `nmcli` 는 Docker 컨테이너의 `veth*` / `docker0` / `br-*` / `l4tbr*` / usb
gadget 을 모두 "ethernet" type 으로 돌려준다. veth 는 컨테이너 통신용이라 실제 LAN 과
무관하게 항상 up 이다. 그래서 함수가 일찍 return 했고 Wi-Fi/AP 가 발동하지 않았다.

**조치**: 인터페이스를 고르는 줄을 다음과 같이 바꿨다.

```bash
for iface in $(nmcli -t -f DEVICE,TYPE,STATE device | \
                awk -F: '$2=="ethernet" && $3!="unmanaged" && \
                         $1!~/^(veth|docker|br-|l4tbr|usb)/ {print $1}'); do
```

- `STATE!=unmanaged` 필터 — NM 이 관리하지 않는 인터페이스 제외
- `veth|docker|br-|l4tbr|usb` blacklist — 컨테이너/브릿지/tethering 제외

dispatcher hook 의 필터도 같은 이유로 동일한 blacklist 를 갖는다. up/down 이벤트는
veth 에서도 발생하기 때문이다.

---

## Remote SSH 전략

두 채널을 병행한다.

| 채널 | 용도 | 안정성 | 주소 |
|---|---|---|---|
| LAN SSH | 기본 (사무실/현장 같은 LAN) | 높음 | `ssh jetson` (LAN IP) |
| Cloudflare tunnel | 원격지 (사용자 명시 요청 시) | 배포 중 흔들림 | `ssh jetson-cf` (`<cf-tunnel>`) |

- **LAN 이 우선이다.** 사용자 memory 규칙에 따라, 원격지 지시가 명시적이지 않으면
  `jetson-cf` 는 쓰지 않는다. 개발 중의 튜닝 반복은 LAN 쪽이 지연이 낮고 안정적이다.
- **CF tunnel 은 Docker rebuild + restart 순간에 흔들린다.** cloudflared 컨테이너가
  compose 재기동에 함께 흔들려 SSH 세션이 순간적으로 끊긴다. 배포 중에는 LAN 이 필수다.

Cloudflare tunnel 은 방화벽 뒤의 사무실에서 원격지 시연장의 장비에 접근해야 할 때만
가치가 있다. 원 저장소는 tunnel token 을 `/etc/birddetect.env` 에 두고, cloudflared
컨테이너가 SSH (22/tcp) 를 `<cf-tunnel>` 호스트 이름으로 노출한다. Public IP 나
포트포워딩 없이 outbound 연결만 쓴다.

---

## AP 모드 (`ap_mode_setup.sh`)

3-tier fallback 의 마지막 단계다. `hostapd` 를 직접 실행하지 않고 NetworkManager 의
`mode ap` + `ipv4.method shared` 를 쓴다. 이렇게 해서 dnsmasq DHCP 와 iptables NAT 를
NM 이 자동으로 설정하게 한다.

핵심 nmcli 절차를 요약하면 다음과 같다.

```bash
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

전제:

- Wi-Fi 칩 firmware 가 AP 모드를 지원해야 한다 (`iw list` 의 `Supported interface modes`
  에 AP).
- PASSWORD 는 최소 8자여야 한다 (WPA-PSK 요건). fallback.sh 가 미리 검증하고, 실패하면
  일찍 종료해 오프라인 상태로 진입한다.
- SSID / PASSWORD 는 환경변수로만 전달한다. git 에는 평문이 없다. 값은
  `/etc/birddetect.env` 안에 보관한다 (root read-only 권한).

비활성화할 때는 `sudo nmcli connection down bd-ap` / `sudo nmcli connection delete bd-ap`
를 쓴다.

---

## 운영자 UI 의 Wi-Fi 관리 (`/api/system/wifi/*`)

컨테이너 `bd-api` 안의 nmcli 가 host NetworkManager 를 DBus 로 직접 조작한다. 이 구성은
2026-07-01 수정으로 자리 잡았다.

- Dockerfile 에 `network-manager` 패키지 추가 (컨테이너 안 nmcli)
- compose 에 `/run/dbus/system_bus_socket` + `/var/run/NetworkManager` bind mount
  (컨테이너 nmcli 가 host NM 을 DBus 로 조작)

가능한 동작은 다음과 같다.

- 주변 SSID 스캔 (신호 세기 표시)
- 새 자격증명 등록 (SSID + 8자+ 암호)
- 저장된 프로필 목록 (autoconnect 상태 포함, "연결" / "삭제" 버튼)
- 현재 상태 (헤더에 "연결: `<SSID>`" 또는 "AP 모드")

host 쪽 wrapper (`/usr/local/bin/bd-nmcli-helper`, sudoers whitelist) 는 감사 로그가
필요할 때만 쓴다. 기본은 DBus 직접 접근이다.

---

## v1.1 — 현장에서 고친 것 (2026-10)

유선이 없는 현장에서 폰 핫스팟으로 운영하면서 세 가지가 드러났다.

### 부팅 Wi-Fi 는 "마지막에 붙었던 것" 먼저

v1.0 의 부팅 스크립트는 환경변수에 적어 둔 SSID 목록만 순서대로 시도했다. 현장에서
대시보드로 새 Wi-Fi 를 등록해 잘 쓰다가도, 재부팅하면 그 SSID 가 목록에 없어 AP
모드로 떨어졌다. UI 로 한 설정이 부팅 경로에 반영되지 않는 구조였다.

바꾼 것:

```
부팅
  ├─ LAN 링크 확인
  ├─ NetworkManager 의 자동 연결이 진행 중이면 끝날 때까지 대기
  ├─ 저장된 프로필을 마지막 연결 시각 내림차순으로 시도
  ├─ (보조) 환경변수 목록
  └─ 전부 실패 → AP
```

- NM 의 자동 연결이 이미 진행 중이면 스크립트는 끼어들지 않고 기다린다.
- 패널에서 등록하는 프로필의 우선순위를 전부 같게 두었다. 우선순위가 다르면 "마지막
  연결" 순서가 무시된다.

원칙: **설정 경로가 둘이면 하나가 다른 하나를 모른다.** 환경변수 목록과 UI 등록이
따로 놀았다. 진실의 원천을 NM 의 저장 프로필 하나로 모았다.

### Wi-Fi 패널 버그 둘

- **자격증명 등록 실패.** 등록을 "지금 그 Wi-Fi 에 연결" 명령으로 구현해 두었는데
  인자 오류로 매번 실패하고 있었다. 고치면서 등록은 **프로필 저장만** 하도록 바꿨다.
  연결은 목록의 "연결" 버튼이 따로 한다. AP 모드에서 등록하는 것이 주 용도인데,
  그때는 무선이 AP 로 쓰이는 중이라 등록과 연결을 묶을 이유가 없다.
- **스캔 거부.** AP 모드이거나 직전 스캔 직후에는 능동 스캔이 거부된다. 캐시된
  결과로 폴백하고, 화면에 그 사실을 적는다.

### 전환에 실패하면 AP 로 돌아온다

"연결" 을 누르는 순간 현재 접속(AP 든 다른 Wi-Fi 든)이 끊긴다. 암호가 틀렸거나 신호가
약해 새 연결이 실패하면, v1.0 에서는 장치가 아무 네트워크에도 없는 상태로 남았다.
원격이면 그대로 접근 불가다. 실패 시 AP 프로필을 다시 올리게 했다.

원격에서 이 전환을 시험하는 일 자체도 문제다. 전환 순간 SSH 세션이 끊기므로,
전환 명령을 세션과 분리된 일회성 유닛으로 띄우고 로그를 남긴 뒤 새 경로로 다시
접속해 결과를 읽었다.

---

## 트러블슈팅

- **`bd-network-fallback.service` 실행 안 됨**
  `sudo journalctl -u bd-network-fallback -b --no-pager | tail -30`

- **항상 AP 모드로 떨어짐**
  - LAN 케이블 접촉 불량: `ip link show eno1`
  - 저장된 Wi-Fi SSID 오타: `nmcli connection show`
  - v1.1: 부팅 스크립트가 옛 버전인지 확인 (UI 로 등록한 프로필을 시도하지 않는 버전)

- **UI Wi-Fi 스캔 503**
  - 컨테이너 안 nmcli 미설치 (초기 배포 문제, 2026-07-01 수정으로 해소)
  - 확인: `sudo docker exec bd-api nmcli device status`

- **LAN 뽑아도 Wi-Fi/AP 로 전환 안 됨**
  dispatcher hook 의 배치를 확인한다.
  ```bash
  ls -l /etc/NetworkManager/dispatcher.d/50-birddetect-fallback
  # → -rwxr-xr-x root root  (0755, root:root)
  ```
  world-writable 이거나 owner 가 잘못되어 있으면 NM 이 조용히 건너뛴다.

- **NM dispatcher hook 이 컨테이너 재기동마다 발동**
  veth blacklist 필터를 확인한다. `docker/br-/veth/l4tbr` prefix 가 제외되지 않으면
  루프에 빠진다.
