# VyOS 라우팅 + Linux 서버 구축 프로젝트

VirtualBox 위에 **VyOS 라우터**와 **Ubuntu 서버 3대**로 가상 네트워크를 만들고, 그 위에 **DNS · HTTP · Mail 서버**를 올려 동작을 검증한 컴퓨터네트워크 텀프로젝트입니다.
라우터 1대짜리 단일 네트워크(Network 1)에서 시작해, 라우터 3대 구성(Network 2)에서 **RIP · OSPF · BGP · Static** 라우팅을 각각 적용하고 링크 장애 시 경로가 어떻게 바뀌는지까지 확인했습니다.

> 부경대학교 컴퓨터네트워크(2024-2학기) Term Project · 이성우
> 발생했던 문제와 해결 과정은 **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** 에 따로 정리했습니다.

## 한눈에 보기

| 영역 | 내용 |
|---|---|
| 가상화 | VirtualBox 7.1.4 · 내부 네트워크(Internal Network)로 L2 구성 |
| 라우터 | VyOS 1.5 rolling (`vyos-1.5-rolling-202411070006`) |
| 서버/클라이언트 | Ubuntu 22.04 LTS ×3 (Net1, Net2, Net3) |
| DNS | Bind9 (정방향 Zone, MX 레코드) |
| HTTP | Apache2 |
| Mail | Postfix + mailutils (STARTTLS 사용) |
| 라우팅 | RIP, OSPF, BGP(eBGP), Static |
| 패킷 분석 | Wireshark |

## 목차

1. [Network 1 — 라우터 1대](#1-network-1--라우터-1대)
2. [Network 2 — 라우터 3대](#2-network-2--라우터-3대)
   - [RIP](#rip) · [OSPF](#ospf) · [BGP](#bgp)
3. [추가 실험 — Static 라우팅](#3-추가-실험--static-라우팅)
4. [정적 vs 동적 라우팅 비교](#4-정적-vs-동적-라우팅-비교)
5. [배운 점](#5-배운-점)
6. [한계와 개선할 점](#6-한계와-개선할-점)

---

## 1. Network 1 — 라우터 1대

라우터 1대에 서로 다른 대역 3개를 붙이고, 각 대역에 Ubuntu PC를 하나씩 둔 구조입니다. PC 한 대를 만든 뒤 복제해서 Net1~3을 구성했습니다.

![Network 1 토폴로지](images/n1-topology.png)

| 장치 | 주소 | 도메인 |
|---|---|---|
| 라우터 eth0 | 192.0.0.1/24 | – |
| 라우터 eth1 | 172.16.0.1/16 | – |
| 라우터 eth2 | 10.0.0.1/8 | – |
| Net1 | 192.0.0.2 | test1.com |
| Net2 | 172.16.0.2 | test2.com |
| Net3 | 10.0.0.2 | test3.com |

### 1-1. VirtualBox / VyOS 설정

라우터와 PC의 어댑터를 같은 **내부 네트워크 이름**(192, 172, 10)으로 묶어 스위치처럼 동작하게 했고, **무작위 모드는 "모두 허용"** 으로 설정했습니다. 기본값(거부)으로 두면 통신이 되지 않았습니다.

![VirtualBox 어댑터 설정](images/vbox-promiscuous.png)

VyOS는 ISO로 설치(`install image`)한 뒤 `set interfaces ethernet ethX address ...` 로 인터페이스 주소를 지정하고 **`commit` → `save`** 로 반영했습니다.

![VyOS 인터페이스 확인](images/vyos-interfaces.png)

### 1-2. Ping 테스트

세 PC 사이의 모든 방향에서 **패킷 손실 0%** 를 확인했고, Wireshark에서 ICMP 요청/응답이 라우터를 거쳐 오가는 것을 같이 확인했습니다.

![PC에서 ping 결과](images/n1-ping-pc.png)
![ICMP 패킷 캡처](images/n1-ping-wireshark.png)

### 1-3. DNS 서버 (Bind9)

Net1에 Bind9을 설치하고 `test1.com`, `test2.com`, `test3.com` 세 개의 Zone을 만들었습니다. 각 PC의 네임서버를 Net1(192.0.0.2)로 지정해 `nslookup`으로 이름 해석을 확인했습니다.

![Zone 파일](images/n1-dns-zone.png)
![nslookup 결과](images/n1-nslookup.png)
![DNS 패킷 캡처](images/n1-dns-wireshark.png)

### 1-4. HTTP 서버 (Apache2)

각 PC에 Apache2를 설치하고, 다른 PC의 브라우저에서 `test1.com` 등 도메인으로 접속해 기본 페이지가 뜨는 것을 확인했습니다. Wireshark에서 DNS 조회 → TCP 연결 → HTTP GET/200 흐름이 보입니다.

![브라우저 접속](images/n1-http-browser.png)
![HTTP 패킷 캡처](images/n1-http-wireshark.png)

### 1-5. 메일 서버 (Postfix)

각 PC에 Postfix를 설치하고 DNS Zone에 **MX 레코드**(`10 mail.test1.com.`)를 추가했습니다. `mailutils`의 `mail` 명령으로 PC 간 송수신을 모두 테스트했습니다.

![Postfix 설정](images/n1-postfix-net1.png)
![SMTP 패킷 캡처 (STARTTLS)](images/n1-mail-smtp-wireshark.png)
![수신된 메일](images/n1-mail-received.png)

---

## 2. Network 2 — 라우터 3대

Network 1의 PC 3대와 라우터를 복제해 **라우터 3대가 삼각형으로 연결된 구조**로 확장했습니다. 라우터마다 PC 대역 1개와 라우터 간 링크 2개를 가집니다.

![Network 2 토폴로지](images/n2-topology.png)

| 링크 | 대역 |
|---|---|
| 라우터1 ↔ 라우터2 | 20.0.0.0/24 |
| 라우터1 ↔ 라우터3 | 30.0.0.0/24 |
| 라우터2 ↔ 라우터3 | 40.0.0.0/24 |

![라우터1 인터페이스](images/n2-router-interfaces.png)

DNS는 Network 1 설정을 그대로 사용했고, HTTP·Mail도 같은 방식으로 프로토콜마다 다시 테스트했습니다.

> **Mail 이슈:** Network 1의 Postfix 설정을 그대로 쓰면 릴레이가 거부됐습니다. 라우터 간 연결 대역(20/30/40.0.0.0/24)을 `mynetworks`에 추가해 해결했습니다. ([자세히](TROUBLESHOOTING.md#3-1-postfix-mynetworks-누락으로-인한-메일-릴레이-거부))
>
> ![mynetworks 추가](images/rip-postfix-mynetworks.png)

### RIP

홉 수를 기준으로 경로를 고르는 거리 벡터 방식입니다. 설정이 간단하지만 최대 홉 15 제한이 있고 대역폭·지연을 보지 않으며, 주기적 업데이트로 트래픽이 늘어납니다.

```
set protocols rip network <address>
```

![RIP 설정](images/rip-config.png)
![RIP 라우팅 테이블 (R 코드)](images/rip-route.png)
![RIP Response 패킷](images/rip-wireshark.png)
![RIP 환경에서 ping](images/rip-ping.png)
![RIP 환경에서 HTTP 접속](images/rip-http.png)
![RIP 환경에서 메일 수신](images/rip-mail.png)

**고장 테스트** — 정상일 때는 라우터1 → 라우터2 직결 경로(2홉)로 가고, 라우터1–라우터2 링크를 끊으면 라우터3을 거쳐 우회합니다.

| 정상 | 링크 단절 후 |
|---|---|
| ![정상 traceroute](images/rip-trace-normal.png) | ![우회 traceroute](images/rip-trace-fault.png) |

### OSPF

링크 상태 방식으로, 각 라우터가 전체 토폴로지를 갖고 Dijkstra 알고리즘으로 최단 경로를 계산합니다. 영역(Area)으로 나눠 관리할 수 있고 장애 복구가 빠릅니다.

```
set protocols ospf area <area-id> network <address>
set protocols ospf parameters router-id <id>
```

![OSPF 설정](images/ospf-config.png)
![OSPF 라우팅 테이블 (O 코드)](images/ospf-route.png)
![OSPF Hello 패킷](images/ospf-wireshark.png)
![OSPF 환경에서 메일 수신](images/ospf-mail.png)

| 정상 | 링크 단절 후 |
|---|---|
| ![정상 traceroute](images/ospf-trace-normal.png) | ![우회 traceroute](images/ospf-trace-fault.png) |

### BGP

AS 사이의 경로를 관리하는 경로 벡터 프로토콜입니다. 라우터마다 별도의 AS 번호(65001 / 65002 / 65003)를 주고 **eBGP**로 이웃을 맺었습니다.

```
set protocols bgp system-as <AS number>
set protocols bgp address-family ipv4-unicast network <network>
set protocols bgp neighbor <peer address> remote-as <peer AS>
```

![BGP 설정](images/bgp-config.png)
![show ip bgp summary](images/bgp-summary.png)
![BGP 환경에서 HTTP 접속](images/bgp-http.png)
![BGP 환경에서 메일 수신](images/bgp-mail.png)

| 정상 | 링크 단절 후 |
|---|---|
| ![정상 traceroute](images/bgp-trace-normal.png) | ![우회 traceroute](images/bgp-trace-fault.png) |

### 프로토콜 비교

| | RIP | OSPF | BGP |
|---|---|---|---|
| 방식 | 거리 벡터 (홉 수) | 링크 상태 (Dijkstra) | 경로 벡터 (AS 경로·속성) |
| 장점 | 설정 간단, 소규모에 적합 | 대규모에 효율적, 장애 복구 빠름 | 정책 기반 경로 제어, 인터넷 표준 |
| 단점 | 홉 제한 15, 수렴 느림, 주기 업데이트 | 설정·관리 복잡 | 설정·유지 관리 매우 복잡, 소규모엔 과함 |
| Administrative Distance | 120 | 110 | 20 (eBGP) / 200 (iBGP) |

---

## 3. 추가 실험 — Static 라우팅

같은 Network 2 구조를 정적 라우팅으로 다시 구성했습니다.

```
set protocols static route <destination> next-hop <next-router>
```

![라우터1 정적 경로 설정](images/static-config.png)
![Static 라우팅 테이블](images/static-netstat.png)
![설정한 경로대로 동작하는 traceroute](images/static-trace.png)

**고장 테스트** — Net2 → Net3 경로를 끊자 우회하지 못하고 `!N`(network unreachable)이 나왔습니다.

![Static 고장 테스트](images/static-fault.png)

## 4. 정적 vs 동적 라우팅 비교

| 특성 | 정적 라우팅 | 동적 라우팅 |
|---|---|---|
| 설정 | 수동 | 자동 |
| 관리 비용 | 낮음 | 높음 |
| 효율성 | 소규모 네트워크 | 대규모 네트워크 |
| 확장성 | 제한적 | 우수 |
| 장애 복구 | 없음 | 자동 복구 |
| 복잡성 | 단순 | 복잡 |

## 5. 배운 점

- 라우터 1대에서는 라우팅 자체보다 **L2 연결(어댑터 이름, 무작위 모드)과 주소 설정**이 먼저 맞아야 한다는 것을 배웠습니다.
- 같은 서버 설정도 **라우터가 늘어나면 그대로 쓸 수 없다**는 것을 Postfix `mynetworks` 문제로 직접 겪었습니다.
- RIP·OSPF는 비교적 수월했고, **BGP는 neighbor/AS 지정이 까다로워** 가장 어려웠습니다.
- 링크를 직접 끊어 보며 동적 라우팅의 **자동 재수렴**과 정적 라우팅의 한계를 눈으로 확인했습니다.

## 6. 한계와 개선할 점

과제 범위(구성 → 동작 확인 → 장애 시 우회 확인)는 모두 마쳤지만, 돌아보면 아쉬운 부분이 있습니다.

| 구분 | 아쉬운 점 | 개선 방향 |
|---|---|---|
| 장애 검증 | 링크 한 곳만 끊고 traceroute로 **우회 여부**만 확인했습니다. 끊긴 동안 ping이 몇 초 실패했는지, 프로토콜별 **수렴 시간**은 측정하지 않았습니다. | 연속 ping과 Wireshark를 켠 채 링크를 끊어 수렴 시간을 RIP·OSPF·BGP별로 비교 |
| 장애 시나리오 | 라우터 자체가 다운되는 경우, 링크를 복구한 뒤 **원래 경로로 돌아오는지**는 다루지 않았습니다. | 라우터 중지·복구 시나리오 추가 |
| BGP | eBGP 이웃 맺기까지만 구현했습니다. 본문에서 설명한 iBGP와 경로 속성·정책(local-pref, MED 등)은 쓰지 않았습니다. | iBGP 구성, 경로 속성으로 선호 경로 조정 |
| 주소 설계 | `192.0.0.0/24`는 사설 대역이 아니라 IANA 예약 대역입니다. 실습망이라 동작에는 문제없었습니다. | 사설 대역(192.168.x.x 등)으로 재설계 |
| 재현성 | 라우터 설정을 스크린샷으로만 남겼고 `show configuration` 출력은 텍스트로 보관하지 않았습니다. | 라우터별 설정을 텍스트 파일로 저장해 `configs/`에 추가 |
| 보안·운영 | 메일은 실습용 자체 서명 인증서(STARTTLS)와 대역 단위 `mynetworks`로 구성했고, 방화벽 규칙·인증은 적용하지 않았습니다. | 방화벽 정책, SMTP 인증, 인증서 정리 |
| 분석 기록 | 스크린샷 위주로 남겨 `.pcapng` 원본이 없어 재분석이 어렵습니다. | 테스트별 pcapng를 이름·시각과 함께 보관 |

## 폴더 구조

```
.
├── README.md             # 프로젝트 개요와 단계별 결과
├── TROUBLESHOOTING.md    # 발생 가능한 문제와 해결 정리
└── images/               # 설정·테스트·패킷 캡처 스크린샷
```
