# [Cisco UCS] iSCSI Boot용 Service Profile 구성 실습 정리

> 출처: Cisco 공식 과정 *Implementing Cisco Unified Computing SAN Connectivity* – "Configure an iSCSI Service Profile" 실습
> 환경: Cisco UCS Manager (UCS Platform Emulator)

---

## 1. 실습 목표

UCS 서버가 **로컬 디스크 없이 iSCSI 스토리지의 LUN에서 OS를 부팅**하도록 Service Profile을 만든다.

서버가 부팅할 때 알아야 하는 것은 세 가지다.

1. **어디로** 접속할까 → Target IP / Target IQN
2. **나는 누구인가** → Initiator IP / Initiator IQN
3. **무엇으로** 부팅할까 → LUN ID

이 정보를 전부 **Service Profile 안의 iSCSI vNIC와 Boot Policy**에 넣는 것이 이번 실습의 핵심이다.

---

## 2. 전체 구성 한눈에 보기

| 항목 | Fabric A | Fabric B |
|---|---|---|
| 데이터·관리용 vNIC | `ethA` (VLAN: DATA1, MGMT-native) | `ethB` (VLAN: DATA1, MGMT-native) |
| iSCSI용 일반 vNIC | `ethBootA` (VLAN: Common-iSCSI native) | `ethBootB` (VLAN: Common-iSCSI native) |
| iSCSI overlay vNIC | `iscsiA` → ethBootA 위에 얹음 | `iscsiB` → ethBootB 위에 얹음 |
| Initiator IQN | `iqn.2024-01.com.example` (공통, 수동 지정) | 〃 |
| Initiator IP | `192.168.90.11` (Static) | `192.168.91.11` (Static) |
| Target IQN | `iqn.2024-01.com.netapp:sn.aaaaaaaaa` | `iqn.2024-01.com.netapp:sn.bbbbbbbbb` |
| Target IP | `192.168.90.1` | `192.168.91.1` |
| LUN ID | 1 | 1 |
| Boot 순서 | Primary iSCSI Boot | Secondary iSCSI Boot |

기타 정책

- UUID Pool: `UUID-POOL`
- MAC Pool: `MAC-POOL`
- Boot Policy: `BOOT-iSCSI` (CD/DVD → iscsiA → iscsiB)
- Maintenance Policy: `MAINT-ACK` (Reboot Policy = User Ack)
- vHBA: 없음 (No vHBAs), Zoning: 없음

---

## 3. 단계별 구성

### 3-1. iSCSI 전용 VLAN 만들기

- **LAN** 탭 → LAN Cloud → VLANs → 우클릭 **Create VLANs**
- Name: `Common-iSCSI`, VLAN ID: `90`, **Common/Global**(양쪽 Fabric 모두)
- 💡 스토리지 트래픽을 관리·서비스 트래픽과 분리하는 것이 베스트 프랙티스이고, 분리해 두면 QoS도 따로 적용할 수 있다.

### 3-2. Service Profile 생성 (Expert 모드)

- **Servers** 탭 → Service Profiles → root 우클릭 → **Create Service Profile (expert)**
- Name: `iSCSI`, UUID Assignment: `UUID-POOL`
- Storage Provisioning: 건너뜀 (Next)

### 3-3. vNIC 4개 만들기 (Networking → Expert)

| vNIC | MAC Pool | Fabric | VLAN |
|---|---|---|---|
| ethA | MAC-POOL | A | DATA1, MGMT(native) |
| ethB | MAC-POOL | B | DATA1, MGMT(native) |
| ethBootA | MAC-POOL | A | Common-iSCSI(native) |
| ethBootB | MAC-POOL | B | Common-iSCSI(native) |

- 💡 iSCSI 부팅용 vNIC는 **iSCSI VLAN을 native**로 지정한다. 부팅 단계(BIOS/옵션 ROM)에서는 VLAN 태깅을 신경 쓰지 않고 바로 통신해야 하기 때문이다.

### 3-4. Initiator IQN 설정

- 같은 화면의 **iSCSI vNICs** 섹션을 펼친다.
- Initiator Name Assignment: **Manual** → `iqn.2024-01.com.example`
- 💡 실무에서는 **IQN Pool**을 만들어 할당하는 경우가 많다. 그래야 Service Profile을 다른 서버로 옮겨도 IQN이 따라가므로 스토리지 igroup을 수정할 필요가 없다.

### 3-5. iSCSI Overlay vNIC 만들기

- Add → Name `iscsiA`, Overlay vNIC: `ethBootA`, VLAN: `Common-iSCSI`
- Add → Name `iscsiB`, Overlay vNIC: `ethBootB`, VLAN: `Common-iSCSI`
- **MAC 주소는 지정하지 않는다.** Cisco VIC는 아래에 깔린 vNIC(ethBootA/B)의 MAC을 그대로 상속한다. 다른 어댑터는 별도 MAC이 필요할 수 있다.
- SAN Connectivity: **No vHBAs**, Zoning: 건너뜀

> **Overlay vNIC란?**
> 일반 vNIC(ethBootA) = 실제 이더넷 통로
> iSCSI vNIC(iscsiA) = 그 위에 "iSCSI 부팅 설정(IQN, IP, Target, LUN)"을 얹은 논리 인터페이스
> 부팅할 때 어댑터는 iscsiA 설정으로 Target에 로그인하고, 그 결과를 **iBFT(iSCSI Boot Firmware Table)**로 OS에 넘겨 준다.

### 3-6. vNIC Placement 확인

- **VMware ESXi**는 첫 번째 vNIC를 관리용(vmnic0)으로 쓰므로 **ethBootA를 맨 앞에 두지 않는다.**
- 다른 OS는 반대로 부팅용 iSCSI vNIC가 PCIe 버스의 첫 번째 장치여야 할 수도 있으니 OS 문서를 확인한다.

### 3-7. Boot Policy 만들기 (`BOOT-iSCSI`)

- Server Boot Order → **Create Boot Policy**
- ✅ Reboot on Boot Order Change
- ✅ Enforce vNIC/vHBA/iSCSI Name (기본값 유지)
- 부팅 순서
  1. Local Devices → **Add CD/DVD**
  2. iSCSI vNICs → **Add iSCSI Boot** → `iscsiA` (Primary)
  3. iSCSI vNICs → **Add iSCSI Boot** → `iscsiB` (Secondary)
- ⚠️ 이름은 overlay vNIC를 만들 때 쓴 이름과 **정확히 같아야** 한다 (Enforce 옵션).
- 만든 정책을 Service Profile의 Boot Policy로 선택한다.

### 3-8. iSCSI Boot Parameters 입력

Boot Order에서 Primary 항목 선택 → **Set iSCSI Boot Parameters**

**Primary (iscsiA)**
- Initiator IP Policy: **Static** → `192.168.90.11`
- Default Gateway: 생략 (실습망에서는 iSCSI를 라우팅하지 않음)
- iSCSI Static Target Interface → Add
  - Target Name: `iqn.2024-01.com.netapp:sn.aaaaaaaaa`
  - IPv4: `192.168.90.1`
  - LUN ID: `1`

**Secondary (iscsiB)**
- Initiator IP: `192.168.91.11`
- Target Name: `iqn.2024-01.com.netapp:sn.bbbbbbbbb`
- IPv4: `192.168.91.1`
- LUN ID: `1`

> 💡 A와 B가 **서로 다른 서브넷(90.x / 91.x)**과 서로 다른 Target 포트를 쓴다. Fabric A와 B가 완전히 독립된 두 경로가 되므로 한쪽 FI나 링크가 죽어도 다른 쪽으로 부팅할 수 있다. FC SAN의 Fabric A/B 이중화와 같은 개념이다.

### 3-9. Maintenance Policy (`MAINT-ACK`)

- Create Maintenance Policy → Name `MAINT-ACK`, Reboot Policy: **User Ack**
- 💡 Service Profile 변경 때문에 재부팅이 필요할 때 **관리자가 승인해야만** 적용된다. 운영 중인 서버가 갑자기 재부팅되는 사고를 막는 정책이다.

### 3-10. 서버에 Associate

- Server Assignment → **Select existing Server** → Rack ID **7** 서버 선택
- Operational Policies 건너뜀 → **Finish** → 경고 확인
- 확인 방법
  - Servers → Service Profiles → root → iSCSI: **Overall Status = OK**, **Assoc State = Associated**
  - Equipment → Rack-Mounts → Servers → Server 7: Service Profile 연결 확인
- ※ UCS Platform Emulator에는 데이터 플레인이 없어서 실제 iSCSI LUN 부팅까지는 확인할 수 없다.

### 3-11. Disassociate (정리)

- Service Profile `iSCSI` 우클릭 → **Disassociate Service Profile** → Yes
- 몇 분 뒤 Server 7에 프로필이 연결 해제됐는지 확인한다 (Scrub Policy가 적용되면 디스크도 정리됨).

---

## 4. 스토리지 쪽에서 맞춰 줘야 할 것 (실습 범위 밖)

UCS 설정만으로는 부팅되지 않는다. 스토리지 Array에서도 다음을 맞춰야 한다.

1. **Volume** 생성
2. **Initiator Group(igroup)**에 서버의 **Initiator IQN** (`iqn.2024-01.com.example`) 등록
3. igroup과 Volume을 매핑하고 **LUN ID = 1**로 노출
4. Target 포트 IP (`192.168.90.1`, `192.168.91.1`)가 각각 VLAN 90/91에 붙어 있어야 함

> FC Boot와 비교하면 "WWPN → IQN", "Zoning → (없음, IP 통신 + igroup)"으로 바뀌는 것 말고는 흐름이 같다.

---

## 5. 트러블슈팅 체크리스트

- [ ] Boot Policy의 iSCSI vNIC 이름 = Overlay vNIC 이름 (대소문자까지)
- [ ] ethBootA/B에 iSCSI VLAN이 **native**로 지정돼 있는가
- [ ] FI 업링크 쪽(상단 스위치)에 VLAN 90/91이 열려 있는가
- [ ] Initiator IP와 Target IP가 같은 서브넷인가 (게이트웨이를 안 넣었다면 필수)
- [ ] 스토리지 igroup에 Initiator IQN이 정확히 등록돼 있는가
- [ ] LUN ID가 스토리지 매핑 값과 Boot Policy 값이 같은가
- [ ] Target IQN 오타 (특히 `sn.aaaaaaaaa`처럼 반복 문자 개수)
- [ ] CHAP을 쓴다면 양쪽 계정·비밀번호가 일치하는가
- [ ] ESXi라면 ethBootA가 첫 번째 vNIC가 아닌가

---

## 6. 메모

- 실습에서는 Initiator IQN을 `iqn.2024-01.com.example`처럼 콜론(`:`) 뒤 고유 이름 없이 넣었다. 실무에서는 `iqn.2024-01.com.example:esxi-01`처럼 호스트를 구분하는 이름까지 붙이는 게 일반적이다.
- 과정 본문에는 Boot Policy 이름이 `BOOT-ISCSI`와 `BOOT-iSCSI`로 섞여 나온다. 실제 입력은 `BOOT-iSCSI` 기준.
