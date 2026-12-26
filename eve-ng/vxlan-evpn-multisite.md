# VXLAN EVPN으로 두 데이터센터 연결하기 (NX-OS CLI)

컨트롤러(NDFC) 없이 NX-OS CLI만으로 두 사이트를 VXLAN EVPN으로 연결한 실습 기록이다. 언더레이부터 한 단계씩 올리고, 단계마다 `show` 명령으로 확인한 뒤 다음으로 넘어갔다. 설정 자체보다 **"이 명령이 왜 필요한가"**를 묻고 답한 내용을 중심으로 정리했다.

> 주소, AS 번호, VLAN, VNI, 이름은 모두 예시 값으로 바꿔 적었다.

## 진행 상태

| 단계 | 내용 | 상태 |
|---|---|---|
| 1 | 언더레이: IPv4 eBGP, loopback 도달성 | 완료 |
| 2 | 오버레이: EVPN 세션, Route Server, BGW | 완료 |
| 3 | L2 확장: VLAN 110 ↔ VLAN 210, VNI 30110 | 완료 (사이트 간 ping 확인) |
| 4 | L3 확장: L3VNI 50100, VRF-Lite | 진행 중 (양쪽 L3VNI Up 확인) |

## 환경

- EVE-NG, Nexus 9000v (NX-OS 10.4), 레거시 스위치와 외부 라우터는 IOL

## 토폴로지

```
      Site 1 (AS 65101)           Core (AS 65100)           Site 2 (AS 65102)

 [Host]-[Access]-[Agg]-[BGW] ------- [Route Server] ------- [VTEP]-[Access]
          VLAN 110 (trunk)     L3            L3                |     VLAN 210
                                                               +-[외부 라우터]
                                                                  VRF-Lite
          <--- VLAN --->  <========= VXLAN 터널 =========>  <--- VLAN --->
```

| 장비 | Lo0 (BGP) | Lo1 (VTEP) | Lo100 (Multi-Site VIP) |
|---|---|---|---|
| BGW | 10.0.0.11 | 10.0.1.11 | 10.0.100.1 |
| VTEP | 10.0.0.21 | 10.0.1.21 | - |
| Route Server | 10.0.0.100 | - | - |

Route Server는 VTEP이 아니다. EVPN 경로를 전달하고 언더레이를 라우팅할 뿐, VXLAN 패킷 안쪽은 보지 않는다.

---

## 1단계. 언더레이

목표는 하나다. **모든 loopback끼리 통신이 되게 하는 것.**

```
route-map RM-LOOPBACK permit 10
  match tag 12345

interface loopback0
  ip address 10.0.0.11/32 tag 12345
interface loopback1
  ip address 10.0.1.11/32 tag 12345

interface Ethernet1/48
  no switchport
  mtu 9216
  ip address 10.1.1.2/30
  no shutdown

router bgp 65101
  router-id 10.0.0.11
  address-family ipv4 unicast
    redistribute direct route-map RM-LOOPBACK
  neighbor 10.1.1.1
    remote-as 65100
    address-family ipv4 unicast
```

**Q. MTU를 왜 9216으로 올리나?**
VXLAN은 원래 프레임에 약 50바이트를 덧붙인다. MTU가 1500이면 호스트가 보낸 1500바이트 패킷이 캡슐화 후 넘친다.

**Q. loopback을 꼭 tag와 redistribute로 광고해야 하나?**
아니다. `network` 문으로도 된다. tag 방식은 loopback을 추가할 때 tag만 붙이면 BGP 설정을 고치지 않아도 된다는 장점이 있다.

---

## 2단계. 오버레이

### Route Server

```
nv overlay evpn

route-map UNCHANGED permit 10
  set ip next-hop unchanged

router bgp 65100
  address-family l2vpn evpn
    retain route-target all
  neighbor 10.0.0.11
    remote-as 65101
    update-source loopback0
    ebgp-multihop 5
    address-family l2vpn evpn
      send-community
      send-community extended
      route-map UNCHANGED out
      rewrite-evpn-rt-asn
  ! neighbor 10.0.0.21 (AS 65102)도 동일
```

### BGW

```
nv overlay evpn
feature nv overlay
feature vn-segment-vlan-based

interface loopback100
  ip address 10.0.100.1/32 tag 12345

evpn multisite border-gateway 65101
  delay-restore time 30

interface Ethernet1/48
  evpn multisite dci-tracking

interface nve1
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  multisite border-gateway interface loopback100

router bgp 65101
  address-family l2vpn evpn
  neighbor 10.0.0.100
    remote-as 65100
    update-source loopback0
    ebgp-multihop 5
    peer-type fabric-external
    address-family l2vpn evpn
      send-community
      send-community extended
      rewrite-evpn-rt-asn
```

Site 2의 VTEP은 여기서 `multisite` 관련 설정과 `peer-type`을 뺀 형태다.

**Q. Route Server에 왜 `retain route-target all`이 필요한가?**
BGP는 자기가 import하지 않는 RT의 EVPN 경로를 버린다. Route Server에는 VRF도 VNI도 없으니, 이 설정이 없으면 전달해야 할 경로까지 모두 버린다.

**Q. `next-hop unchanged`가 없으면?**
eBGP는 광고할 때 next-hop을 자기 주소로 바꾼다. 그러면 상대 VTEP이 터널을 Route Server로 보내는데, Route Server는 VTEP이 아니라서 통신이 되지 않는다.

**Q. `update-source`를 빼면?**
TCP 출발지가 물리 인터페이스 주소가 된다. 상대는 loopback 주소로 neighbor를 설정했으니 모르는 상대로 보고 거부한다.

**Q. loopback을 왜 세 개로 나누나?**
켜지고 꺼지는 시점이 서로 다르기 때문이다. NX-OS는 부팅 후 NVE source loopback을 일정 시간 내려 두는데(hold-down), BGP가 같은 loopback을 쓰면 세션까지 함께 막힌다.

| Loopback | 역할 |
|---|---|
| Lo0 | BGP 세션과 router-id (컨트롤 플레인) |
| Lo1 | 자기 VTEP 주소, PIP (데이터 플레인) |
| Lo100 | 같은 사이트의 BGW가 공유하는 Multi-Site VIP |

---

## 3단계. L2 확장

```
! BGW                                  ! VTEP
vlan 110                               vlan 210
  vn-segment 30110                       vn-segment 30110

interface nve1                         interface nve1
  member vni 30110                       member vni 30110
    multisite ingress-replication          ingress-replication protocol bgp
    ingress-replication protocol bgp

! 양쪽 공통
evpn
  vni 30110 l2
    rd auto
    route-target import auto
    route-target export auto
```

**Q. 양쪽 VLAN 번호가 달라도 되나?**
된다. VLAN은 스위치 안에서만 의미가 있고, 사이트 사이에서 L2 망을 구분하는 것은 VNI다.

**Q. VNI를 VLAN에 매핑하면 결국 VXLAN도 4094개가 한계 아닌가?**
**스위치 한 대**에는 그 한계가 남는다. 하지만 VLAN 번호를 스위치마다 재사용할 수 있으므로 **패브릭 전체**의 세그먼트 수는 4094개를 넘을 수 있다.

**Q. Type-3 경로는 무엇인가?**
"나도 이 VNI를 쓰니 브로드캐스트를 내게도 보내 달라"는 광고다. 이 목록이 있어야 ARP 요청을 상대 VTEP에 복제해 보낼 수 있다. VNI를 설정하면 바로 생기고, 호스트 위치를 알리는 Type-2는 MAC을 학습한 뒤에 생긴다.

---

## 4단계. L3 확장 (진행 중)

```
vlan 3100
  vn-segment 50100

vrf context TENANT-A
  vni 50100
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn

interface Vlan3100
  vrf member TENANT-A
  ip forward
  no shutdown

interface nve1
  member vni 50100 associate-vrf
```

**Q. 서브넷이 다르면 그냥 라우팅하면 되지 않나?**
VRF를 나눌 필요가 없다면 그렇다. L3VNI는 **VRF를 분리한 채로** 공용 망을 건너야 할 때 필요하다. 일반 IP 패킷에는 어느 VRF 것인지 표시가 없어서, 중간 장비가 모든 VRF를 알거나 패킷에 꼬리표를 붙여야 한다. L3VNI가 그 꼬리표다.

| | L2VNI | L3VNI |
|---|---|---|
| VNI가 뜻하는 것 | 어느 L2 망인가 | 어느 VRF인가 |
| 전달 기준 | 목적지 MAC | 목적지 IP |
| 쓰는 경우 | 같은 서브넷이 양쪽에 필요할 때 | 서브넷이 다르고 VRF 분리가 필요할 때 |

---

## RD와 RT

| | RD (Route Distinguisher) | RT (Route Target) |
|---|---|---|
| 하는 일 | 같은 prefix를 **서로 다른 경로로 구분** | 경로를 **어느 VRF/VNI로 가져갈지** 결정 |
| 있는 곳 | 경로(NLRI)의 일부 | 경로에 붙는 extended community |
| 양쪽이 같아야 하나 | 아니다 | export와 import가 맞아야 한다 |
| `auto` 값 (L2VNI) | router-id:(VLAN + 32767) | ASN:VNI |

RT auto에는 ASN이 들어가므로 eBGP로 연결된 두 사이트의 RT는 서로 다르다. `rewrite-evpn-rt-asn`이 경로를 받을 때 RT의 ASN을 자기 것으로 바꿔 이 문제를 해결한다.

---

## 트러블슈팅 기록

### 1. 경로도 있고 ping도 되는데 BGP가 올라오지 않음
- **증상:** loopback 간 EVPN 세션이 Idle. Route Server에서는 `no outgoing interface`로 표시됨. 상대 loopback으로 ping은 정상.
- **원인:** `ebgp-multihop` 누락. eBGP는 기본적으로 직접 연결된 상대만 허용한다. ping은 라우팅 테이블만 보므로 이 제한이 드러나지 않는다.
- **해결:** loopback으로 맺는 eBGP neighbor에 `ebgp-multihop 5` 추가.
- **배운 점:** ping 성공은 도달성만 증명한다. loopback eBGP는 경로, `update-source`, `ebgp-multihop`, address-family를 따로 확인해야 한다.

### 2. EVPN 세션은 정상인데 Multi-Site VIP가 Down
- **증상:** `show nve interface nve1 detail`에서 bgw-if가 oper Down, 이유는 `Fabric isolated`.
- **원인:** BGW 아래에 VXLAN 패브릭이 없어 fabric-tracking 포트가 하나도 없었다. BGW는 사이트 안으로 전달할 길이 없다고 판단해 VIP를 내린다.
- **해결:** Up 상태인 L3 포트에 `evpn multisite fabric-tracking`을 지정. 타이머(hold-down 180초, fabric convergence 135초, delay-restore 30초)가 끝난 뒤 oper Up 확인.
- **주의:** 실습용 우회책이다. 운영망에서는 실제 Spine 방향 링크에 지정한다.

### 3. 상대 VTEP이 VIP가 아니라 PIP로 보임
- **증상:** Site 2의 `show nve peers`에 BGW가 VIP(10.0.100.1)가 아닌 PIP(10.0.1.11)로 나타남.
- **해석:** 오류가 아니다. VIP는 사이트 안의 다른 VTEP에게서 받은 경로를 재발행할 때 쓰인다. 이 구성에서는 호스트가 BGW에 직접 붙어 있어 PIP로 광고된다.
- **한계:** 따라서 이 실습에서는 VIP를 통한 재발행과 VXLAN 재캡슐화를 확인하지 못했다. BGW 아래에 Leaf를 추가해 확인할 예정이다.

---

## 확인 명령 모음

| 확인할 것 | 명령 |
|---|---|
| 언더레이 | `show ip bgp summary`, `ping <loopback> source <loopback>` |
| EVPN 세션 | `show bgp l2vpn evpn summary` |
| NVE와 VIP 상태 | `show nve interface nve1 detail` |
| VNI 상태 | `show nve vni` |
| 상대 VTEP | `show nve peers` |
| 브로드캐스트 복제 대상 | `show nve vni ingress-replication` |
| 호스트 MAC | `show l2route evpn mac all`, `show mac address-table` |

## 다음 계획

- [ ] VRF-Lite로 외부 경로를 받아 L3VNI로 상대 사이트까지 전달
- [ ] BGW 아래에 Leaf를 추가해 VIP 재발행과 재캡슐화를 패킷 캡처로 확인
- [ ] CoPP 적용
