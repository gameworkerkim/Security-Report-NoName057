# 🇰🇷 NoName057(16) — 한국 정부 대상 DDoS 공격 분석 리포트

> **러시아 연계 핵티비스트 그룹의 한국 정부·핵심 인프라 공격 분석 및 국가 사이버 방어·공세 역량 강화 권고**

<div align="center">

[![TLP](https://img.shields.io/badge/TLP-CLEAR-success.svg)](https://www.first.org/tlp/)
[![Version](https://img.shields.io/badge/version-1.0-blue.svg)]()
[![Last Updated](https://img.shields.io/badge/updated-2026--04--18-orange.svg)]()
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Language](https://img.shields.io/badge/lang-한국어-red.svg)](./README.md)

**🇰🇷 한국어** | [🇺🇸 English](./README.en.md)

</div>

---

## 📌 요약 (TL;DR)

> **2026년 4월 17일 17시경, 친러시아 핵티비스트 그룹 NoName057(16)이 한국 외교부, 산업통상자원부, LH, 한국가스공사(KOGAS), 한국수력원자력(KHNP), 한국원자력연구원(KAERI), KEPCO Nuclear Fuel 등 8개 이상의 정부·핵심 인프라 기관에 동시 DDoS 공격을 개시했다.**

### ⚠️ 전략적 판단

이번 공격은 기술적으로는 초보 수준의 DDoS이지만, 정치적으로는 **한국이 새로운 '사이버 압박 외교(Cyber Coercive Diplomacy)'의 정식 대상 국가군에 편입되었음을 알리는 선언**이다. 2024년 11월의 1차 공격이 '경고'였다면, 2026년 4월의 이번 공격은 '본격화' 단계이며, 향후 12~24개월 내 ICS/OT 계층까지 확대되는 3단계 공격이 전개될 가능성이 높다.

### ✅ 권고 핵심

- 사이버사령부·국정원·KISA·과기정통부를 잇는 **상설 합동 대응 TF** 재편
- ICS/OT 격리 수준을 EU·NATO 기준으로 상향
- DDoSia C2 차단을 위한 ISP 차원의 **BGP flowspec 자동 방어**
- **공세적 사이버 작전(Active Cyber Defense)** 법적 근거 명문화
- 한·미·일·유럽 공동 TI 공유체계 가입

---

## 📚 목차

1. [사건 개요](#1-사건-개요)
2. [위협 행위자 프로파일: NoName057(16)](#2-위협-행위자-프로파일-noname05716)
3. [#OpSouthKorea 캠페인 분석](#3-opsouthkorea-캠페인-분석)
4. [지정학적 해석](#4-지정학적-해석)
5. [정부 권고 액션 리스트](#5-정부-권고-액션-리스트)
6. [리스크 매트릭스](#6-리스크-매트릭스)
7. [결론 및 정책 제언](#7-결론-및-정책-제언)
8. [레퍼런스](#8-레퍼런스)

---

## 1. 사건 개요

### 1.1 공격 개시 및 차단

2026년 4월 17일(금) **17시경**, 대한민국 외교부 공식 홈페이지가 분산서비스거부(DDoS) 공격을 받아 일시적 접속 지연 상태에 빠졌다. 외교부는 사건 발생 직후 언론 공지를 통해 *"국가정보자원관리원(NIRS)과의 공조로 공격은 차단되었으며 현재 정상 운영 중"*이라고 발표했다.

동일 시점 전후로 NoName057(16)의 공식 텔레그램 채널에는 `#OpSouthKorea` 해시태그와 함께 아래 기관들에 대한 동시 DDoS 공격 주장이 게시되었다. 일부 대상에는 `dead by ping` (ICMP 응답 불가) 상태까지 도달했다는 자백성 선전이 포함되었다.

### 1.2 피격 대상 기관 (공격자 주장 기준)

| 분류 | 기관 | 국가 기능상 역할 |
|---|---|---|
| 정책 라인 | 외교부 (MOFA) | 우크라이나 지원 정책 주관부처 ✅ *피해 공식 확인* |
| 정책 라인 | 산업통상자원부 (MOTIE) | 에너지·통상 정책 주관부처 |
| 공공 서비스 | 한국토지주택공사 (LH) | 주거·국토개발 행정 인프라 |
| 공공 서비스 | 한국지역난방공사 | 수도권 열공급 인프라 |
| 🔴 에너지 인프라 | 한국가스공사 (KOGAS) | 천연가스 수급 |
| 🔴 에너지 인프라 | 한국수력원자력 (KHNP) | 원자력·수력 발전소 운영 |
| 🔴 에너지 인프라 | 한국원자력연구원 (KAERI) | 원자력 R&D 중추 |
| 🔴 에너지 인프라 | KEPCO Nuclear Fuel (KNF) | 원전 연료 단독 공급자 |

> **⚠️ 타겟 선정의 의미**
> 공격 대상 구성을 보면 **(1) 정책 결정 라인 + (2) 공공 서비스 + (3) 원자력·에너지 인프라**까지 3개 계층이 동시 포함된다. 이는 무작위가 아니라 *"우크라이나 지원 정책 결정 → 국민 일상 체감 → 국가 중추 신경망"* 순서로 압박을 상향할 수 있음을 과시하는 **구조적 타겟팅**이다.

---

## 2. 위협 행위자 프로파일: NoName057(16)

### 2.1 그룹 개요

NoName057(16)은 **2022년 3월** 러시아의 우크라이나 전면 침공 직후 등장한 친러시아 성향 핵티비스트 집단으로, 현재 DarkWebSonar·SOCRadar·Cyble 등 주요 TI 업체가 공통으로 **'세계에서 가장 활발한 핵티비스트 그룹'**으로 평가하고 있다.

| 지표 | 수치 |
|---|---|
| 누적 관측 공격 건수 (2024.10~2026.01) | **5,500+ 건** |
| 최근 90일 공격 건수 | **894 건** |
| 활성 자원자 네트워크 | **4,000+ 명** |
| 지원 플랫폼 | Windows / Linux / Android / Docker VPS |

> 미국 법무부(DOJ) 2025년 기소문과 Check Point Research의 스타일로메트리 분석은 이 그룹이 러시아 군정보총국(**GRU**) 및 **CISM**(Centre for the Study and Network Monitoring of the Youth Environment)으로부터 기반시설·운영 지침·기술 도구를 제공받는 **사실상의 국가 지원(state-sponsored) 구조**임을 시사한다.

### 2.2 공격 인프라: DDoSia 플랫폼

NoName057(16)의 대표 무기는 **DDoSia**라 불리는 크라우드소싱 봇넷이다. 전통적 봇넷과 달리 사용자가 자발적으로 도구를 설치하고 **암호화폐 보상(리더보드 기반)**을 받는 구조다.

**기술적 특징:**

- **공격 벡터**: HTTP/HTTP2 Flood, TCP SYN Flood, UDP Flood, Slowloris, TLS Handshake 고갈 공격
- **회피 기법**: 런타임 문자열 난독화, AES-GCM 암호화된 C2 통신, User-Agent 회전, 프록시 체인, 안티-VM 탐지
- **동적 타겟팅**: C2 서버가 타겟 목록을 실시간 갱신 → 바이너리 재배포 없이 캠페인 피벗 가능
- **디바이스별 작전 분할**: 자원자 단말의 대역폭·OS에 따라 서로 다른 공격 방식 할당
- **지정학적 동조성**: NATO 가입, 제재 발표, 무기 지원 발표 등 정치 이벤트 **24~72시간 이내** 공격 개시

### 2.3 Operation Eastwood 이후의 재건력

2025년 7월 14~17일 **유로폴·유로저스트 주도의 다국적 작전 'Operation Eastwood'**은 NoName057(16)의 **100대 이상 C2 서버를 압수**하고 프랑스·스페인에서 주요 운영자 2명을 검거, 러시아 국적 피의자 6명에 대한 국제 체포영장을 발부했다. 그러나 **그룹은 불과 수 주 내에 인프라를 재구축**했고, 이후 EU·우크라이나·NATO 회원국에 대한 공격을 재개했다.

> **💡 핵심 교훈**: Operation Eastwood의 결과는 *"기술적 차단 + 법집행 협력"*만으로는 러시아 영토 내에 본부를 둔 핵티비스트 그룹을 영구 무력화할 수 없음을 입증했다. 방어는 **'근절'이 아니라 '지속적 영향 완화'**의 관점에서 설계되어야 한다.

---

## 3. #OpSouthKorea 캠페인 분석

### 3.1 캠페인 타임라인

| 시기 | 사건 | 의미 |
|---|---|---|
| 2024.11 | NoName057(16) + Cyber Army of Russia Reborn + Alixsec의 한국 정부 기관 1차 DDoS | 우크라이나 무기 지원 관련 발언에 대한 **경고성 타격**. 연합 공격 구조 확인. |
| 2025.03 | 친팔레스타인 RipperSec 그룹의 한국 정부 사이트 DDoS | 한국이 **중동·우크라이나 양대 갈등축** 모두에서 이념적 타겟 풀에 포함. |
| 2025.07 | Operation Eastwood으로 NoName057(16) 일부 인프라 무력화 | 한국은 **공동 작전 참여국에 미포함** → 정보 접근성 격차 발생. |
| **2026.04.17** | **외교부 외 8개 기관 동시 DDoS** | **국가 중추 신경망까지 타겟 확대. '역량 과시' 단계로 전이.** |
| 예상: 2026 하반기 | ICS/OT 계층 스캐닝 및 HMI 노출 테스트 | 유럽 Z-Pentest·Dark Engine 패턴의 **한국 이식 가능성**. |

### 3.2 캠페인 목적 분석

<details>
<summary><b>시나리오 A — 심리전 (Psychological Operation)</b></summary>

표면적 목적은 **"한국의 우크라이나 지원 정책 변경 유도"**지만, 실제 달성하려는 효과는 국내 여론의 분열이다:

1. 정부 대응 역량에 대한 국민 의심 확산
2. 우크라이나 지원 찬반 논쟁의 재점화
3. *"우리가 러시아의 적으로 분류되었다"*는 사실의 체감화
4. 결과적으로 정책 결정 비용을 높이는 구조
</details>

<details>
<summary><b>시나리오 B — 실제 공격 전초전 (Pre-attack Reconnaissance)</b></summary>

DDoS 자체보다 위험한 것은 **공격 과정에서 수집되는 방어 측 데이터**다:

1. 각 기관의 DDoS 대응 시간·임계치
2. NIRS의 라우팅 변경 패턴
3. ISP 차단 정책
4. 민관 협력 체계의 병목 지점

이는 향후 본격 APT 작전이나 ICS 공격을 위한 **표적 정찰(target reconnaissance)**로 재활용될 수 있다.
</details>

### 3.3 한국의 상대적 취약성

유럽 경험과 비교할 때 한국은 다음 4가지 구조적 취약성을 갖는다:

1. **공급망 의존도**: 세계 최고 수준의 반도체·배터리 수출 의존 경제 → 통관·물류 DDoS가 곧 수출 신뢰도 훼손으로 직결
2. **에너지 수입 의존**: 원유 100%·천연가스 97% 수입 → KOGAS·KHNP 공격의 심리적 충격 지수가 유럽 평균보다 높음
3. **단일 서버 집중도**: 중앙집중식 국정자원(NIRS) 구조는 효율적이나 동시 다중 타겟 공격에 대한 분산성 열위
4. **사이버 TI 네트워크 격차**: EU-CERT, Five Eyes, NATO-CCDCOE 등 주요 정보 공유 허브에 공식 참여국이 아니므로 **IOC·C2 정보 수신에 12~72시간 지연**

---

## 4. 지정학적 해석

### 4.1 Cyber Coercive Diplomacy의 부상

2020년대 중반 이후 러시아가 체계화한 모델은 전통적 **"외교·군사·경제제재"** 3축 외에 **"사이버 핵티비즘"을 정식 4번째 레버**로 편입시킨 것이다.

| 전통적 구조 | 현재 구조 |
|---|---|
| 외교 → 협상 | 외교 + 사이버 → **압박** |
| 군사 → 억제 | 군사 + 사이버 → **여론 조작** |
| 경제제재 → 경제적 타격 | 제재 + 사이버 → **신뢰 훼손** |

**특징:**
- 국가의 공식 책임은 회피(`plausible deniability`)하면서 메시지는 명확히 전달
- 표적 국가의 **여론을 직접 겨냥** → 정책 결정자에게 간접 압박
- 공격 강도가 **사법적 대응 임계치 이하**로 조정되어 전쟁 행위 선언이 어려움
- 피해국이 대응 시 '과잉 대응' 비판을 받게 되는 **비대칭 구조**

### 4.2 한국에 대한 시사점

한국은 2025년 이후 다음과 같은 정책 궤도로 인해 러시아의 **'비우호국'** 분류에 고정되었다:

- (a) 우크라이나 무기 지원 논의 지속
- (b) NATO IP4(인도태평양 4개국) 프레임 편입
- (c) 미·일·한 안보 3각 강화
- (d) 러시아 원유·LNG 수입 감축

> **🎯 전략적 결론**: NoName057(16)의 공격을 **'한 번의 해킹 사건'이 아닌 '장기 압박 캠페인의 서곡'**으로 인식해야 한다. 대응 프레임은 **'사건 대응(Incident Response)'에서 '캠페인 대응(Campaign Response)'**으로 전환되어야 하며, 이는 기술 조치가 아닌 **국가 사이버 교리(doctrine) 차원의 재설계**를 요구한다.

---

## 5. 정부 권고 액션 리스트

### 5.1 🚨 [T+72시간] 긴급 조치

| # | 조치 | 주관 | KPI |
|---|---|---|---|
| U-1 | 피격 8개 기관 NIRS 우회 백업 경로 활성화 및 Anycast DNS 이중화 | 국정자원·과기정통부 | 가용성 99.9% 회복 |
| U-2 | DDoSia C2 도메인·IP IoC 전면 차단(통신3사 BGP flowspec) | KISA·ISP | C2 트래픽 95%+ 차단 |
| U-3 | 동일 캠페인 대상 후보 기관(국방부·방사청·통일부·관세청·인천공항공사) 선제 강화 | 국정원 사이버안보센터 | 취약점 스캔 완료 |
| U-4 | 대국민 긴급 커뮤니케이션 (정부 대응 상황 투명 공개) | 행안부·문체부 | 오보·유언비어 유입 차단 |
| U-5 | 미 CISA·영 NCSC·유럽 ENISA와 긴급 IoC 공유 채널 가동 | 국정원·외교부 | 24시간 내 상호 IoC 교환 |

### 5.2 🔶 [T+30일] 단기 조치

| # | 조치 | 주관 | KPI |
|---|---|---|---|
| S-1 | 사이버사령부·국정원·KISA·과기정통부 상설 합동 TF 재편 | NSC 사이버 조정관 | 주 2회 정례 운영 개시 |
| S-2 | 공공기관 DDoS 복원성 평가 전수조사 | KISA·감사원 | 평가 완료율 100% |
| S-3 | ICS/OT 자산 인터넷 노출(HMI·VNC·SCADA) 전수조사 및 격리 | KHNP·KEPCO·KOGAS·한수원중앙연구원 | 노출 자산 0건 |
| S-4 | 원자력 전용 SOC(Nuclear SOC) 구성 및 IAEA NSS-17-T 이행률 공표 | 원자력안전위·KHNP | IAEA 이행율 95%+ |
| S-5 | 핵티비스트 Telegram 상시 모니터링(한·영·러 3개 국어) | 국정원 사이버안보센터 | 신규 캠페인 탐지 평균 6시간 이내 |
| S-6 | 민간 TI 기업과의 공공 데이터 공유 MOU 체결 | KISA | 참여 기업 10개 이상 |

### 5.3 🔷 [T+6개월] 중기 조치 — 방어 역량 재편

#### 🏗️ 가. 기술적 인프라
- [ ] 국정자원 구조 분산화: **지리적 3중 이중화(Active-Active-Active)** 구조로 전환
- [ ] ISP 레벨 DDoS 자동 완화 의무화 법제화 — **100Gbps 이상 자동 스크러빙**
- [ ] **Zero Trust Architecture**(NIST SP 800-207) 공공기관 2027년까지 100% 도입
- [ ] 국가 DNS Sinkholing 인프라 구축

#### ⚖️ 나. 법·제도
- [ ] **사이버안보기본법** 제정 완성 (국회 계류 중 우선 심의)
- [ ] **Active Cyber Defense** 법적 근거 명문화 — 해외 봇넷 C2에 대한 제한적 무력화 권한 부여
- [ ] 해킹 피해 의무 신고제 확대 — 가용성 훼손(DDoS)까지 신고 대상 확장

#### 🌐 다. 국제 협력
- [ ] **NATO CCDCOE** 기여국(Contributing Participant) 지위 획득
- [ ] INTERPOL Cyber Fusion Centre 정보 공유 강화
- [ ] 한·미·일 사이버 공동 훈련 (가칭 `Pacific Shield`) 연례화

### 5.4 🟢 [T+12개월] 장기 조치 — 공세 역량 구축

> **⚡ 정책 판단이 필요한 영역**
> 공세적 사이버 역량은 방어 중심 한국의 오래된 정책 공리(公理)를 재검토하는 중대 사안이다. 그러나 러시아·북한·중국이 각각 GRU·정찰총국·MSS를 통해 공세 역량을 상시 운용하는 현실을 고려할 때, 한국도 최소한의 **'대칭적 억지력(symmetric deterrence)'**은 구축해야 한다.

#### 공세 역량 3단계 구축

| Tier | 명칭 | 내용 |
|---|---|---|
| **Tier 1** | 반격 (Retaliation) | 명시적 공격이 귀속된 봇넷·C2·DDoSia 노드에 대한 법적 근거 하의 무력화 |
| **Tier 2** | 억지 (Deterrence) | 공격 주체 대상 인프라에 대한 지속적 관찰·접근 확보 및 필요시 가시적 대응 |
| **Tier 3** | 선제 (Preemption) | 구체적·임박한 공격 징후 시 사전 차단 — **최고 정치적 결정 영역** |

#### 인적 자본 확보
- [ ] **국가사이버안보전문인력 양성계획 3.0** — 연 2,000명 상급 공격·방어 전문가 배출
- [ ] **예비군 사이버 작전부대** 창설 — 민간 보안 전문가 자원 예비군 편성
- [ ] 해커톤·CTF 국가 대회 상금 현실화 (상위 3팀 총상금 10억원+)

#### 산업 생태계
- [ ] 국산 DDoS 방어·TI 플랫폼 공공 조달 우대 (**30%+ 가산점**)
- [ ] 사이버 보안 특화 R&D 예산 연 **1조원** 규모 확대
- [ ] 해외 매출 50%+ 보안 기업 **'사이버 강소기업 100'** 선정 육성

---

## 6. 리스크 매트릭스

향후 12개월 리스크 시나리오 (🔴 = 우선 대응 리스크):

| # | 리스크 시나리오 | 발생 가능성 | 영향도 | 핵심 완화 수단 |
|---|---|---|---|---|
| R1 | 동일 그룹의 2~3차 DDoS 반복 (월 1회+) | 매우 높음 | 낮음-중간 | BGP flowspec, 국제 IoC 공유 |
| R2 | 공격 대상의 지자체·지방 공공기관으로 확대 | 높음 | 중간 | 광역 지자체 SOC 신설 |
| 🔴 R3 | 타 친러 그룹(Z-Pentest, Dark Engine, Sector 16) **합동 캠페인** | 높음 | 중간-높음 | TI 공유 강화, 공동 훈련 |
| 🔴 R4 | DDoS에서 **ICS/OT HMI 노출 스캐닝**으로 전이 | 중간-높음 | **높음** | S-3, S-4 조치 선행 |
| 🔴 R5 | 국가 선거·정상회담 전후 집중 공격 | 높음 | 중간 | 이벤트 캘린더 기반 선제 강화 |
| R6 | 랜섬 DDoS(RDDoS) 금전 협박 | 낮음-중간 | 중간 | 경찰청 사이버수사대 공조 |
| 🔴 R7 | **북한 연계 그룹의 편승 공격 및 위장** | 중간 | **매우 높음** | 귀속(attribution) 역량 강화 |
| 🔴 R8 | 공급망 공격으로의 전이 | 낮음 | **매우 높음** | SBOM 의무화, 공급망 검증 |

> 특히 **R4(ICS/OT 전이) 및 R7(북한 편승·위장)**은 단순 DDoS 대응 차원을 넘어 **국가 안보 차원**의 대응이 필요하다.

---

## 7. 결론 및 정책 제언

2026년 4월 17일 NoName057(16)의 공격은 세 가지 관점에서 평가되어야 한다.

### 7.1 세 관점의 평가

| 관점 | 평가 |
|---|---|
| **기술적** | 공격 자체의 수준은 낮다. NIRS 공조로 신속 차단됨. 이 관점만 보면 "가벼운 소동"에 불과. |
| **정치적** | 한국이 **'러시아 비우호국 목록'의 공식 작전 대상**으로 분류되었음을 알리는 공개 선언. |
| **전략적** | **사이버 공격이 외교 수단으로 활용되는 새로운 국제질서**의 한국 적용 사례. 교리·조직·법제·예산 재설계 요구. |

### 7.2 최종 정책 제언 5대 원칙

1. **'사건 대응' → '캠페인 대응'** 프레임 전환
2. **'방어 일변도' → '균형 억지'** — 공세 역량 법적·조직적 근거 명문화
3. **'국가 단독' → '민관 융합'** — 민간 TI 전문성과 공공 권한의 체계적 결합
4. **'국내 완결형' → '국제 네트워크형'** — NATO CCDCOE·Five Eyes·EU-CERT 동등 협력 지위
5. **'기술 중심' → '교리·사람 중심'** — 인적자본·교리·법제도가 기술보다 우선하는 투자 재배분

---

> **✍️ 작성자 소견**
> 본 보고서 작성자는 2009년 7·7 DDoS 대응 이후 17년간 한국의 사이버 방어가 *'방어 장비 구매'와 '사후 신고·조사' 중심*으로 진화해왔음을 관찰해왔다. 그러나 이번 NoName057(16) 사건은 그 패러다임의 한계를 드러낸다. **공격자는 국가이며, 공격은 외교이고, 전장은 국민의 인식이다.** 한국이 이 새로운 현실에 맞는 사이버 교리를 수립하지 못한다면, 2026년 4월의 경고를 **2027~2028년의 재앙으로 마주하게 될 위험**을 피할 수 없다.

---

## 8. 레퍼런스

### 📰 사건 1차 보도
- [머니투데이 — 외교부 디도스 공격 받아 홈페이지 한 때 '먹통' (2026.04.17)](https://www.mt.co.kr/politics/2026/04/17/2026041722111729219)
- [서울경제 — 외교부 디도스 공격 받아 홈페이지 한때 먹통 (2026.04.17)](https://www.sedaily.com/article/20034013)

### 🔬 NoName057(16) / DDoSia 기술 분석
- [AhnLab ASEC — 국내 기관들을 DDoS 공격 중인 DDoSia 악성코드 분석 보고서](https://asec.ahnlab.com/ko/84426/)
- [SOCRadar — NoName057(16) and DDoSia Project Analysis](https://socradar.io/blog/noname05716-and-ddosia-project-analysis-russia/)
- [DarkWebSonar — Dark Web Most Wanted 2026: NoName057(16)](https://darkwebsonar.io/blog/dark-web-most-wanted-2026-noname057/)
- [DigiCert Vercara — NoName057(16) Threat Brief](https://vercara.digicert.com/resources/noname05716)
- [Cyberpress — NoName057(16) DDoSia-Driven DDoS Campaign Against NATO](https://cyberpress.org/noname05716-nato-ddos-campaign/)

### 👮 법집행·국제 대응
- [Eurojust — Hacktivist group responsible for cyberattacks on critical infrastructure taken down (Operation Eastwood)](https://www.eurojust.europa.eu/news/hacktivist-group-responsible-cyberattacks-critical-infrastructure-europe-taken-down)
- [The Hacker News — Europol Disrupts NoName057(16)](https://thehackernews.com/2025/07/europol-disrupts-noname05716-hacktivist.html)
- [BankInfoSecurity — EU Authorities Take Down Pro-Russian Hacktivist Collective](https://www.bankinfosecurity.com/eu-authorities-take-down-pro-russian-hacktivist-collective-a-28985)

### 📈 핵티비스트 위협 동향
- [Cyble — Hacktivists Escalate Critical Infrastructure Attacks In 2025](https://cyble.com/blog/hacktivists-critical-infrastructure-attacks-2025/)
- [GovInfoSecurity — Russian DDoS Groups Frothing After Europe Backs Ukraine](https://www.govinfosecurity.com/blogs/russian-ddos-groups-frothing-after-europe-backs-ukraine-p-3831)

### 📖 정책·표준
- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- [IAEA Nuclear Security Series No. 17 — Computer Security at Nuclear Facilities](https://www.iaea.org/publications/10412/computer-security-at-nuclear-facilities)
- [NATO CCDCOE — Cooperative Cyber Defence Centre of Excellence](https://ccdcoe.org/)
- [ENISA — EU Agency for Cybersecurity Threat Landscape](https://www.enisa.europa.eu/topics/cyber-threats)

### 🇰🇷 한국 관련 배경 자료
- [위키백과 — 7·7 DDoS 공격 (2009년)](https://ko.wikipedia.org/wiki/7%C2%B77_DDoS_%EA%B3%B5%EA%B2%A9)
- [전자신문 — 무슬림 해킹조직, 한국 정부 사이트 디도스 공격 (2025.03)](https://www.etnews.com/20250310000215)
- [보안뉴스 — 한국은행, 새해 첫날 디도스 공격 받은 것으로 드러나](https://m.boannews.com/html/detail.html?idx=125407)
- [The Diplomat — The Iran Crisis Is Fueling South Korea's Drive for Nuclear Energy (2026.03)](https://thediplomat.com/2026/03/the-iran-crisis-is-fueling-south-koreas-drive-for-nuclear-energy/)

---

## 📝 인용 방법 (Citation)

본 리포트를 인용하실 경우 다음과 같이 표기해 주십시오:

```bibtex
@techreport{kim2026noname057,
  author      = {Kim, Dennis (김호광)},
  title       = {NoName057(16) 한국 정부 대상 DDoS 공격 분석:
                 국가 사이버 방어·공세 역량 강화 권고},
  institution = {Betalabs Threat Intelligence Team},
  year        = {2026},
  month       = {April},
  type        = {TI Alert},
  version     = {1.0}
}
```

일반 인용 형식:

> Kim, D. (2026). *NoName057(16) 한국 정부 대상 DDoS 공격 분석*. Betalabs TI Team. TI Alert v1.0, 2026-04-18.

---

## ⚖️ 라이선스

본 문서는 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 라이선스 하에 배포됩니다.
자유롭게 공유·수정할 수 있으며, **출처 표기 및 동일 라이선스**로 재배포해야 합니다.

---

## ✉️ 연락 및 기여

- **작성자**: Dennis Kim (김호광)
- **소속**: CEO, 주식회사 베타랩스 (Betalabs Inc.)
- **이메일**: gameworker@gmail.com
- **GitHub**: [@gameworkerkim](https://github.com/gameworkerkim)
- **기여 가이드**: 오탈자·팩트체크·IoC 추가는 Issue 또는 PR로 제출해 주시기 바랍니다.

> **🛡️ 면책 조항**: 본 보고서는 공개 출처 정보(OSINT)에 기반한 독립적 분석이며, Betalabs 및 작성자의 개인적 견해를 반영합니다. 정부 기관의 공식 입장이 아니며, 정책 결정의 유일한 근거로 사용되어서는 안 됩니다. 일부 피격 기관 목록은 공격자 측의 주장 기반이며, 공식 피해 확인은 외교부에 한정됩니다.

<div align="center">

**이 리포트가 유용하셨다면 ⭐ Star로 응원해 주세요.**

*NoName057(16) 캠페인은 현재 진행형이며, 본 리포트는 주요 사건 발생 시 갱신됩니다.*

</div>
