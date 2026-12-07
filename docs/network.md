# 네트워크 fallback + Wi-Fi 관리

시연장의 네트워크는 예측 불가능하다. 유선 랜이 없거나, 되던 LAN 이 시연 도중
빠지거나, 인터넷이 없어도 로컬 UI 는 살아있어야 한다. Jetson Orin Nano 의
Wi-Fi 칩은 STA/AP 동시 모드 불가라 fallback 은 물리적으로 상호 배타적이다.
이 제약 위에서 다음 3-tier fallback + LIVE 감지 훅을 갖췄다.

원 저장소 (private) 대응 (이 showcase 저장소에는 실 스크립트 없음):
- `infra/jetson/network_fallback.sh` — 부팅 시 우선순위 결정
- `infra/jetson/nm-dispatcher-fallback.sh` — LIVE LAN down 훅
- `infra/jetson/ap_mode_setup.sh` — AP 모드 활성 (hostapd via NM `mode ap`)
- `infra/jetson/systemd/bd-network-fallback.service` — 부팅 시 1회 실행
- `docs/network_setup.md` — 배치·트러블슈팅 (private repo 안 상세 절차)

---

## 요구사항

- **부팅 시**: LAN 있으면 LAN, 없으면 저장된 Wi-Fi client, 그것도 없으면 AP 모드로
  스스로 올라와 운영자 폰/노트북에서 UI 접근 가능해야 함.
- **원격지 배포**: 개발자가 사무실에서 원격 SSH 로 접속. LAN 안정성 있을 땐 LAN
  SSH, 없거나 원격지에서는 Cloudflare tunnel 을 통해 접속.
- **LIVE 유선 뽑기 대응**: 시연 도중 LAN 케이블 제거 → 자동 무선 전환 (재부팅 없이).

## 3-tier fallback 흐름

```
부팅 시작
  │
  ├─ 5초: LAN (이더넷) 링크 감지 → 있으면 → LAN 사용, 종료
  │
  ├─ 저장된 Wi-Fi 순회 (BD_WIFI_KNOWN_SSIDS 우선순위, 각 30초 timeout)
  │     v1.1: 저장된 프로필을 "마지막 연결 시각" 순으로 먼저 시도 (아래 v1.1 절)
  │
  └─ 모두 실패 → AP 모드 fallback (bd-ap connection)
        - SSID: <AP-SSID>          (env: BD_AP_SSID)
        - Pass: <AP-PASSWORD>       (env: BD_AP_PASSWORD, 8자+)
        - IP:   <edge-ap-ip>        (default 192.168.42.1)
        - 운영자가 SSID <AP-SSID> 접속 → http://<edge-ap-ip>:8080 로 UI 사용
        - Wi-Fi 관리 패널에서 새 자격증명 등록 → 저장된 프로필의 "연결" 클릭
          → AP 종료 → 새 Wi-Fi 재접속
```

### 하드웨어 제약 (반복 명시)

Jetson 의 Wi-Fi 칩(예: M.2 RTL8822CE) 은 STA/AP 동시 불가. **AP 활성 동안엔 Wi-Fi
로 인터넷 X**. LAN 이 fallback out. 그러나 AP 활성 중에도 로컬 서비스 (bd-*, kiosk)
는 계속 운영되므로 시연은 문제 없다.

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

- `Type=oneshot + RemainAfterExit=yes` — 부팅 시 1회 실행 후 유닛 활성 상태 유지.
- `Before=birddetect.service` — compose (bd-*) 기동 전에 반드시 네트워크 결정 끝냄.
- 실패해도 dependent service 를 막지 않음 — 오프라인 상태로 진입 (AP 도 못 뜨면
  로컬 접속만 가능).

## NM dispatcher hook (LIVE LAN down 감지)

부팅 시 1회 fallback 만으로는 LIVE LAN 뽑기 시나리오를 못 잡는다. 시연 중 유선을
빼도 wifi/AP 로 자동 전환되지 않아 재부팅해야 하는 문제. 2026-07-13 신규 추가.

배치: `/etc/NetworkManager/dispatcher.d/50-birddetect-fallback` (root:root, 0755).
NetworkManager 는 world-writable 스크립트를 조용히 거부하므로 권한 필수.

핵심 필터 로직:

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

- **이더넷만 대상** — WiFi 이벤트로 다시 이 훅이 호출되면 loop 위험. `eno/eth/enp/enx`
  prefix 만 허용.
- **veth/docker/br-/l4tbr blacklist** — Docker container 의 veth 는 컨테이너
  통신용이라 up/down 이 잦음. 걸러내지 않으면 컨테이너 재기동마다 fallback 재실행.
- **`bd-ap` activated 시 skip** — AP 를 다시 재생성하면 `ap_mode_setup.sh` 가
  `nmcli connection delete → add` 로 재시작하며 접속된 폰이 모두 drop. LAN down
  이벤트가 실 물리적 케이블 제거일 수 있지만 AP 활성 중이면 이미 fallback 결과
  반영 상태.
- **background + setsid** — NM dispatcher 는 blocking 이면 자체 timeout. 즉시
  return 필수. `nohup` 대신 `setsid` 로 새 세션 → NM 프로세스가 종료해도 자식
  프로세스는 살아 fallback 완주.
- **2초 sleep** — NM 이벤트 안정화 (연속 dispatch 방지).

---

## 회귀 스토리: veth 오판 (2026-07-13)

fallback.sh 의 `_check_lan_up` 이 최초에는 이렇게 되어 있었다:

```bash
for iface in $(nmcli -t -f DEVICE,TYPE device | awk -F: '$2=="ethernet"{print $1}'); do
    state=$(cat "/sys/class/net/${iface}/operstate" 2>/dev/null || echo "unknown")
    [[ "${state}" == "up" ]] && return 0
done
```

증상: LAN 케이블을 뽑아도 wifi/AP 로 전환 안 됨.

원인: `nmcli` 는 Docker container 의 `veth*` / `docker0` / `br-*` / `l4tbr*` / usb
gadget 을 모두 "ethernet" type 으로 리턴한다. veth 는 컨테이너 통신용이라 실 LAN
과 무관하게 항상 up → 조기 return → wifi/AP 미발동.

Fix:

```bash
for iface in $(nmcli -t -f DEVICE,TYPE,STATE device | \
                awk -F: '$2=="ethernet" && $3!="unmanaged" && \
                         $1!~/^(veth|docker|br-|l4tbr|usb)/ {print $1}'); do
```

- `STATE!=unmanaged` 필터 — NM 이 관리 안 하는 인터페이스 제외
- `veth|docker|br-|l4tbr|usb` blacklist — 컨테이너/브릿지/tethering 제외

dispatcher hook 의 필터도 같은 이유로 동일 blacklist 를 갖는다 (up/down 이벤트가
veth 로도 발생하므로).

---

## Remote SSH 전략

두 채널을 병행한다:

| 채널 | 용도 | 안정성 | 주소 |
|---|---|---|---|
| LAN SSH | 기본 (사무실/현장 같은 LAN) | 높음 | `ssh jetson` (LAN IP) |
| Cloudflare tunnel | 원격지 (사용자 명시 요청 시) | 배포 중 흔들림 | `ssh jetson-cf` (`<cf-tunnel>`) |

- **LAN 이 우선**. 사용자 memory 규칙: 원격지 지시가 명시적이지 않으면 `jetson-cf`
  금지. 개발 중 튜닝 loop 는 LAN 이 저지연 + 안정.
- **CF tunnel 은 Docker rebuild + restart 순간 흔들림**. cloudflared 컨테이너가
  compose 재기동에 함께 흔들려 SSH 세션이 순간 drop. 배포 중엔 LAN 필수.

Cloudflare tunnel 은 방화벽 뒤 사무실에서 원격지 시연장 장비를 접근해야 할 때만
가치가 있다. 원 저장소는 tunnel token 을 `/etc/birddetect.env` 에 두고 cloudflared
컨테이너가 SSH (22/tcp) 를 `<cf-tunnel>` 호스트 이름으로 노출한다. Public IP /
포트포워딩 없이 outbound-only.

---

## AP 모드 (`ap_mode_setup.sh`)

fallback 3-tier 의 마지막 단계. `hostapd` 를 직접 실행하지 않고 NetworkManager 의
`mode ap` + `ipv4.method shared` 를 사용해 dnsmasq DHCP + iptables NAT 를 NM 이
자동 설정하게 한다.

핵심 nmcli 절차 (요약):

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

- Wi-Fi 칩 firmware 가 AP 모드 지원 (`iw list` 의 `Supported interface modes` 에 AP).
- PASSWORD 는 최소 8자 (WPA-PSK 요건). fallback.sh 가 사전 검증 후 실패 시 조기
  종료 (오프라인 진입).
- SSID / PASSWORD 는 환경변수로만 전달. git 에 평문 없음. `/etc/birddetect.env`
  안 보관 (root read-only 권한).

비활성화: `sudo nmcli connection down bd-ap` / `sudo nmcli connection delete bd-ap`.

---

## 운영자 UI 의 Wi-Fi 관리 (`/api/system/wifi/*`)

컨테이너 `bd-api` 안 nmcli 가 host NetworkManager 를 DBus 로 직접 조작한다.
2026-07-01 fix 로 정착:

- Dockerfile 에 `network-manager` 패키지 추가 (컨테이너 안 nmcli)
- compose 에 `/run/dbus/system_bus_socket` + `/var/run/NetworkManager` bind mount
  (컨테이너 nmcli 가 host NM 을 DBus 로 조작)

가능 동작:

- 주변 SSID 스캔 (신호 세기 표시)
- 새 자격증명 등록 (SSID + 8자+ 암호)
- 저장된 프로필 목록 (autoconnect 상태 포함, "연결" / "삭제" 버튼)
- 현재 상태 (헤더에 "연결: <SSID>" 또는 "AP 모드")

Host-side wrapper (`/usr/local/bin/bd-nmcli-helper`, sudoers whitelist) 는 감사
로그가 필요할 때만. 기본은 DBus 직접 접근.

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
  - 저장된 wifi SSID 오탐: `nmcli connection show`
  - v1.1: 부팅 스크립트가 옛 버전인지 확인 (UI 로 등록한 프로필을 시도하지 않는 버전)

- **UI wifi 스캔 503**
  - 컨테이너 안 nmcli 미설치 (초기 배포 문제, 2026-07-01 fix 로 해소)
  - 확인: `sudo docker exec bd-api nmcli device status`

- **LAN 뽑아도 wifi/AP 로 전환 안 됨**
  dispatcher hook 배치 확인:
  ```bash
  ls -l /etc/NetworkManager/dispatcher.d/50-birddetect-fallback
  # → -rwxr-xr-x root root  (0755, root:root)
  ```
  world-writable / 잘못된 owner 면 NM 이 조용히 skip.

- **NM dispatcher hook 이 컨테이너 재기동마다 발동**
  veth blacklist 필터 확인. `docker/br-/veth/l4tbr` prefix 가 제외되지 않으면 loop.
