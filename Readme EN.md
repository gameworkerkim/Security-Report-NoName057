# 🇰🇷 NoName057(16) — South Korea Government DDoS Campaign Analysis

> **Threat intelligence analysis of a Russia-linked hacktivist group's DDoS attacks against South Korean government and critical infrastructure, with policy recommendations for strengthening national cyber defense and offensive capabilities.**

<div align="center">

[![TLP](https://img.shields.io/badge/TLP-CLEAR-success.svg)](https://www.first.org/tlp/)
[![Version](https://img.shields.io/badge/version-1.0-blue.svg)]()
[![Last Updated](https://img.shields.io/badge/updated-2026--04--18-orange.svg)]()
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Language](https://img.shields.io/badge/lang-English-blue.svg)](./README.en.md)

[🇰🇷 한국어](./README.md) | **🇺🇸 English**

</div>

---

## 📌 TL;DR

> **On April 17, 2026, around 17:00 KST, the pro-Russian hacktivist group NoName057(16) launched simultaneous DDoS attacks against eight or more South Korean government and critical infrastructure organizations, including the Ministry of Foreign Affairs (MOFA), Ministry of Trade, Industry and Energy (MOTIE), LH, Korea Gas Corporation (KOGAS), Korea Hydro & Nuclear Power (KHNP), Korea Atomic Energy Research Institute (KAERI), and KEPCO Nuclear Fuel.**

### ⚠️ Strategic Assessment

Technically, the attack is rudimentary DDoS. Politically, however, it is a **public declaration that South Korea has been formally admitted to the target set of a new "Cyber Coercive Diplomacy" doctrine**. If the November 2024 attack was a *warning*, the April 2026 attack is the *operationalization phase*. A third phase involving ICS/OT-layer reconnaissance and limited demonstration is likely within the next 12–24 months.

### ✅ Key Recommendations

- Establish a **standing joint task force** linking Cyber Command, NIS, KISA, and the Ministry of Science and ICT
- Raise ICS/OT isolation standards to EU/NATO baseline
- Deploy ISP-level **BGP flowspec automated defense** for DDoSia C2 interdiction
- Codify legal authority for **Active Cyber Defense**
- Join the ROK-US-Japan-EU joint TI sharing framework

---

## 📚 Table of Contents

1. [Incident Summary](#1-incident-summary)
2. [Threat Actor Profile: NoName057(16)](#2-threat-actor-profile-noname05716)
3. [#OpSouthKorea Campaign Analysis](#3-opsouthkorea-campaign-analysis)
4. [Geopolitical Interpretation](#4-geopolitical-interpretation)
5. [Government Action List](#5-government-action-list)
6. [Risk Matrix](#6-risk-matrix)
7. [Conclusion & Policy Recommendations](#7-conclusion--policy-recommendations)
8. [References](#8-references)

---

## 1. Incident Summary

### 1.1 Attack Initiation and Mitigation

At approximately **17:00 KST on Friday, April 17, 2026**, the official website of the Republic of Korea Ministry of Foreign Affairs came under a distributed denial-of-service (DDoS) attack, resulting in temporary access disruption. Shortly after the incident, MOFA issued a media notice stating that *"in coordination with the National Information Resources Service (NIRS), the attack was successfully blocked and the website is now operating normally."*

Around the same time, NoName057(16)'s official Telegram channel posted claims of simultaneous DDoS attacks against the organizations below, under the `#OpSouthKorea` hashtag. Some targets were reportedly driven to `dead by ping` (ICMP unresponsive) status.

### 1.2 Targeted Organizations (Per Attacker Claims)

| Category | Organization | National Function |
|---|---|---|
| Policy Line | Ministry of Foreign Affairs (MOFA) | Lead ministry for Ukraine support policy ✅ *Damage officially confirmed* |
| Policy Line | Ministry of Trade, Industry and Energy (MOTIE) | Energy and trade policy |
| Public Service | Korea Land and Housing Corporation (LH) | Housing and national land administration |
| Public Service | Korea District Heating Corporation | Metropolitan heat supply |
| 🔴 Energy Infra | Korea Gas Corporation (KOGAS) | Natural gas supply |
| 🔴 Energy Infra | Korea Hydro & Nuclear Power (KHNP) | Nuclear and hydroelectric operator |
| 🔴 Energy Infra | Korea Atomic Energy Research Institute (KAERI) | Nuclear R&D center |
| 🔴 Energy Infra | KEPCO Nuclear Fuel (KNF) | Sole nuclear fuel supplier |

> **⚠️ Significance of Target Selection**
> The target composition spans **three tiers simultaneously: (1) policy decision-making line, (2) public services, and (3) nuclear/energy infrastructure**. This is not random but rather a **structured targeting pattern** demonstrating the ability to escalate pressure along the sequence of *"Ukraine policy decisions → citizens' daily life → national nervous system."*

---

## 2. Threat Actor Profile: NoName057(16)

### 2.1 Group Overview

NoName057(16) emerged in **March 2022**, just days after Russia's full-scale invasion of Ukraine, as a pro-Russian hacktivist collective. Leading threat intelligence vendors including DarkWebSonar, SOCRadar, and Cyble consistently rate it as the **"most active hacktivist group in the world."**

| Metric | Value |
|---|---|
| Cumulative attacks observed (Oct 2024–Jan 2026) | **5,500+** |
| Attacks in last 90 days | **894** |
| Active volunteer network | **4,000+** |
| Supported platforms | Windows / Linux / Android / Docker VPS |

> The 2025 U.S. Department of Justice indictments and Check Point Research's stylometric analysis suggest that the group operates under a **de facto state-sponsored structure**, receiving infrastructure, operational direction, and technical tooling from Russia's **GRU** (Main Intelligence Directorate) and **CISM** (Centre for the Study and Network Monitoring of the Youth Environment).

### 2.2 Attack Infrastructure: The DDoSia Platform

NoName057(16)'s signature weapon is a crowdsourced botnet known as **DDoSia**. Unlike traditional botnets, users voluntarily install the tool and are compensated via **cryptocurrency rewards based on a leaderboard system**.

**Technical Characteristics:**

- **Attack vectors**: HTTP/HTTP2 floods, TCP SYN floods, UDP floods, Slowloris, TLS handshake exhaustion
- **Evasion**: Runtime string obfuscation, AES-GCM-encrypted C2 traffic, User-Agent rotation, proxy chains, anti-VM detection
- **Dynamic targeting**: C2 servers push updated target lists in real time — no binary redistribution required for campaign pivots
- **Device-aware tasking**: Attack methods adapt to volunteer device bandwidth and OS
- **Geopolitical synchronicity**: Campaigns launch within **24–72 hours** of political triggers (NATO accessions, sanctions announcements, weapons aid declarations)

### 2.3 Post-Operation Eastwood Resilience

From **July 14–17, 2025**, the multinational **"Operation Eastwood"** coordinated by Europol and Eurojust dismantled over **100 C2 servers** of NoName057(16), arrested two key operators in France and Spain, and issued international warrants for six Russian nationals. Yet **the group rebuilt its infrastructure within weeks** and resumed attacks against EU, Ukrainian, and NATO targets.

> **💡 Key Lesson**: Operation Eastwood demonstrated that *"technical interdiction + law enforcement cooperation"* alone cannot permanently neutralize hacktivist groups headquartered inside Russian territory. Defense must be designed around **"continuous impact mitigation," not "eradication."**

---

## 3. #OpSouthKorea Campaign Analysis

### 3.1 Campaign Timeline

| Date | Event | Significance |
|---|---|---|
| Nov 2024 | 1st Korea DDoS campaign (NoName057(16) + Cyber Army of Russia Reborn + Alixsec) | **Warning strike** following remarks on Ukraine weapons aid. Coalition attack structure confirmed. |
| Mar 2025 | Pro-Palestinian RipperSec group DDoS against Korean gov sites | Korea now in ideological target pool for **both Middle East and Ukraine conflict axes**. |
| Jul 2025 | Operation Eastwood disrupts part of NoName057(16) infrastructure | Korea **not a participating nation** → information access gap. |
| **Apr 17, 2026** | **Simultaneous DDoS on MOFA + 7 others** | **Target expanded to national nervous system. Transition to 'capability demonstration' phase.** |
| Est. H2 2026 | ICS/OT layer scanning, HMI exposure testing | Likely **transplant of European Z-Pentest / Dark Engine patterns** to Korea. |

### 3.2 Campaign Objective Analysis

<details>
<summary><b>Scenario A — Psychological Operation</b></summary>

The surface objective is *"pressuring South Korea to change its Ukraine support policy,"* but the actual target is domestic public opinion:

1. Diffusing public doubt over government response capacity
2. Reigniting the Ukraine-support debate
3. Making tangible the fact that *"we have been classified as Russia's adversary"*
4. Ultimately raising the political cost of policy decisions
</details>

<details>
<summary><b>Scenario B — Pre-attack Reconnaissance</b></summary>

More dangerous than the DDoS itself is the **defender-side telemetry harvested during the attack**:

1. Each agency's DDoS response time and threshold
2. NIRS routing change patterns
3. ISP blocking policies
4. Bottlenecks in public-private coordination

This data can be weaponized for future **target reconnaissance** supporting full APT or ICS operations.
</details>

### 3.3 Korea's Relative Vulnerabilities

Compared with European precedents, Korea faces four structural vulnerabilities:

1. **Supply chain dependence**: World-leading semiconductor and battery export dependency → customs/logistics DDoS translates directly into export credibility damage
2. **Energy import dependence**: 100% crude oil and 97% natural gas imported → psychological impact index of KOGAS/KHNP attacks exceeds European averages
3. **Centralized server concentration**: The centralized NIRS architecture is efficient but structurally disadvantaged against simultaneous multi-target attacks
4. **Cyber TI network gap**: As a non-member of EU-CERT, Five Eyes, and NATO CCDCOE, Korea faces **12–72 hour lag** in receiving IoC and C2 intelligence

---

## 4. Geopolitical Interpretation

### 4.1 The Rise of Cyber Coercive Diplomacy

Since the mid-2020s, Russia has formalized a model that adds **"cyber hacktivism as a fourth lever"** alongside the traditional three of *diplomacy, military, and economic sanctions*.

| Traditional Structure | Current Structure |
|---|---|
| Diplomacy → Negotiation | Diplomacy + Cyber → **Coercion** |
| Military → Deterrence | Military + Cyber → **Opinion manipulation** |
| Sanctions → Economic damage | Sanctions + Cyber → **Credibility erosion** |

**Characteristics:**
- Official state responsibility denied (`plausible deniability`), message delivered clearly
- **Directly targets the public opinion** of the victim state → indirect pressure on policymakers
- Attack intensity calibrated **below the threshold of legal/military response** — act-of-war declaration is difficult
- Any victim response invites accusations of "overreaction" — **asymmetric structure**

### 4.2 Implications for Korea

Since 2025, Korea has been fixed in Russia's **"unfriendly state" category** due to the following policy trajectory:

- (a) Continued discussion of Ukraine weapons aid
- (b) Inclusion in NATO IP4 (Indo-Pacific Four) framework
- (c) Strengthening of the ROK-US-Japan security triangle
- (d) Reduction of Russian crude and LNG imports

> **🎯 Strategic Conclusion**: NoName057(16)'s attack must be interpreted not as *"a single hacking incident"* but as *"the prelude to a long-term pressure campaign."* The response frame must shift from **Incident Response → Campaign Response**, which demands not technical adjustments but **a national cyber doctrine redesign**.

---

## 5. Government Action List

### 5.1 🚨 [T+72h] Urgent Actions

| # | Action | Lead Agency | KPI |
|---|---|---|---|
| U-1 | Activate NIRS bypass backup routes and Anycast DNS redundancy for 8 impacted agencies | NIRS, MSIT | Restore 99.9% availability |
| U-2 | Block all DDoSia C2 domains/IPs at ISP level (Telcom-3 BGP flowspec) | KISA, ISPs | 95%+ C2 traffic blocked |
| U-3 | Preemptively harden likely next-wave targets (MND, DAPA, MOU, KCS, Incheon Airport Corp.) | NIS Cyber Security Center | Vulnerability scan completed |
| U-4 | Emergency public communications (transparent disclosure of gov response) | MOIS, MCST | Prevent disinformation influx |
| U-5 | Activate emergency IoC sharing channels with US CISA, UK NCSC, EU ENISA | NIS, MOFA | Mutual IoC exchange within 24h |

### 5.2 🔶 [T+30d] Short-term Actions

| # | Action | Lead Agency | KPI |
|---|---|---|---|
| S-1 | Establish standing joint task force (Cyber Command + NIS + KISA + MSIT) | NSC Cyber Coordinator | Bi-weekly operations launched |
| S-2 | Full resilience audit of all public DDoS defenses | KISA, Board of Audit | 100% audit completion |
| S-3 | Audit and isolate internet-exposed ICS/OT assets (HMI/VNC/SCADA) | KHNP, KEPCO, KOGAS, KAERI | Zero exposed assets |
| S-4 | Establish a dedicated Nuclear SOC and publish IAEA NSS-17-T compliance rate | NSSC, KHNP | IAEA compliance ≥95% |
| S-5 | 24/7 hacktivist Telegram monitoring in Korean, English, and Russian | NIS Cyber Security Center | New campaign detected ≤6h on avg |
| S-6 | MOUs with private TI firms for public data sharing | KISA | 10+ participating firms |

### 5.3 🔷 [T+6mo] Mid-term — Defense Capability Restructuring

#### 🏗️ A. Technical Infrastructure
- [ ] Decentralize NIRS into **geographically distributed 3-site Active-Active-Active** architecture
- [ ] Mandate ISP-level DDoS auto-mitigation — **auto-scrubbing contracts for ≥100Gbps** traffic
- [ ] **Zero Trust Architecture** (NIST SP 800-207) — 100% public sector adoption by 2027
- [ ] Build national DNS Sinkholing infrastructure

#### ⚖️ B. Legal & Institutional
- [ ] Finalize the **Cybersecurity Basic Act** (expedite pending legislation)
- [ ] Codify **Active Cyber Defense** legal authority — limited takedown of foreign botnet C2s
- [ ] Expand mandatory breach reporting — include **availability attacks (DDoS)**

#### 🌐 C. International Cooperation
- [ ] Secure **NATO CCDCOE Contributing Participant** status
- [ ] Strengthen INTERPOL Cyber Fusion Centre sharing
- [ ] Annualize ROK-US-Japan cyber joint exercises (tentative name: `Pacific Shield`)

### 5.4 🟢 [T+12mo] Long-term — Offensive Capability Buildout

> **⚡ A Policy Judgment Area**
> Offensive cyber capability is a material revision of Korea's long-held defense-oriented policy axiom. However, given that Russia, North Korea, and China each operate continuous offensive capabilities through GRU, RGB, and MSS respectively, Korea must construct at minimum a **symmetric deterrence posture**.

#### Three-Tier Offensive Capability Framework

| Tier | Name | Content |
|---|---|---|
| **Tier 1** | Retaliation | Legally authorized neutralization of attributed botnets, C2s, and DDoSia nodes |
| **Tier 2** | Deterrence | Persistent observation and access to adversary infrastructure with visible responses as required |
| **Tier 3** | Preemption | Preventive interdiction upon specific imminent attack indicators — **strictly a top-level political decision** |

#### Human Capital
- [ ] **National Cyber Security Talent Development Plan 3.0** — 2,000 senior offensive/defensive experts annually
- [ ] Establish **cyber reservist force** — drawing on private-sector security professionals
- [ ] Realistic prize money for national hackathons and CTFs (top 3 teams: KRW 1+ billion pool)

#### Industrial Ecosystem
- [ ] **Public procurement preference** for domestic DDoS defense and TI platforms (+30% weighting)
- [ ] Expand cybersecurity R&D budget to **KRW 1 trillion/year**
- [ ] Launch **"Cyber Hidden Champions 100"** program for security firms with 50%+ export ratio

---

## 6. Risk Matrix

12-month forward risk scenarios (🔴 = priority response):

| # | Risk Scenario | Likelihood | Impact | Primary Mitigation |
|---|---|---|---|---|
| R1 | 2nd/3rd DDoS waves by same group (monthly+) | Very High | Low–Med | BGP flowspec, international IoC sharing |
| R2 | Target expansion to regional governments | High | Medium | Regional SOC establishment |
| 🔴 R3 | **Coordinated campaign** with other pro-Russia groups (Z-Pentest, Dark Engine, Sector 16) | High | Med–High | Enhanced TI sharing, joint exercises |
| 🔴 R4 | Transition from DDoS to **ICS/OT HMI exposure scanning** | Med–High | **High** | Execute S-3, S-4 early |
| 🔴 R5 | Concentrated attacks around national elections, summits | High | Medium | Event-calendar-driven hardening |
| R6 | Ransom DDoS (RDDoS) extortion | Low–Med | Medium | Cyber Investigation Unit coordination |
| 🔴 R7 | **Piggyback / false-flag attacks by North Korea-linked groups** | Medium | **Very High** | Attribution capability enhancement |
| 🔴 R8 | Transition to supply chain attack | Low | **Very High** | Mandatory SBOM, supply chain verification |

> **R4 (ICS/OT transition) and R7 (DPRK piggyback/false flag)** require responses beyond simple DDoS mitigation — they demand **national security-level** mobilization.

---

## 7. Conclusion & Policy Recommendations

The April 17, 2026 NoName057(16) attack must be evaluated from three perspectives.

### 7.1 Three Perspectives

| Perspective | Assessment |
|---|---|
| **Technical** | The attack itself is unsophisticated. Swiftly blocked with NIRS support. From this view alone, a "minor disturbance." |
| **Political** | A public declaration that Korea has been **formally classified as an operational target** on Russia's "unfriendly states" list. |
| **Strategic** | A Korean application case of **the new international order where cyber attacks function as diplomatic instruments**. Demands doctrinal, organizational, legal, and budgetary redesign. |

### 7.2 Five Principles for Final Policy Recommendations

1. **"Incident Response" → "Campaign Response"** frame transition
2. **"Defense-only" → "Balanced Deterrence"** — codify offensive capability legally and organizationally
3. **"State alone" → "Public-private fusion"** — systematic integration of private TI expertise with public authority
4. **"Domestic-closed" → "International-networked"** — equal cooperation status with NATO CCDCOE, Five Eyes, EU-CERT
5. **"Technology-centric" → "Doctrine/people-centric"** — reallocate investment so that human capital, doctrine, and law precede technology

---

> **✍️ Author's Note**
> Having observed Korean cyber defense since the 7.7 DDoS incident of 2009, I have watched our national posture evolve along the axes of *"defensive equipment procurement"* and *"post-incident investigation"* for 17 years. The NoName057(16) incident exposes the limits of that paradigm. **The attacker is a state; the attack is diplomacy; the battlefield is public perception.** If Korea fails to construct a cyber doctrine suited to this new reality, the warning of April 2026 will be followed by **the catastrophe of 2027–2028**.

---

## 8. References

### 📰 Primary Incident Reporting
- [MoneyToday — MOFA website disrupted by DDoS attack (Apr 17, 2026, Korean)](https://www.mt.co.kr/politics/2026/04/17/2026041722111729219)
- [Seoul Economic Daily — MOFA homepage temporarily down due to DDoS (Apr 17, 2026, Korean)](https://www.sedaily.com/article/20034013)

### 🔬 NoName057(16) / DDoSia Technical Analysis
- [AhnLab ASEC — DDoSia malware analysis report on attacks against Korean institutions (Korean)](https://asec.ahnlab.com/ko/84426/)
- [SOCRadar — NoName057(16) and DDoSia Project Analysis](https://socradar.io/blog/noname05716-and-ddosia-project-analysis-russia/)
- [DarkWebSonar — Dark Web Most Wanted 2026: NoName057(16)](https://darkwebsonar.io/blog/dark-web-most-wanted-2026-noname057/)
- [DigiCert Vercara — NoName057(16) Threat Brief](https://vercara.digicert.com/resources/noname05716)
- [Cyberpress — NoName057(16) DDoSia-Driven DDoS Campaign Against NATO](https://cyberpress.org/noname05716-nato-ddos-campaign/)

### 👮 Law Enforcement & International Response
- [Eurojust — Hacktivist group responsible for cyberattacks on critical infrastructure taken down (Operation Eastwood)](https://www.eurojust.europa.eu/news/hacktivist-group-responsible-cyberattacks-critical-infrastructure-europe-taken-down)
- [The Hacker News — Europol Disrupts NoName057(16)](https://thehackernews.com/2025/07/europol-disrupts-noname05716-hacktivist.html)
- [BankInfoSecurity — EU Authorities Take Down Pro-Russian Hacktivist Collective](https://www.bankinfosecurity.com/eu-authorities-take-down-pro-russian-hacktivist-collective-a-28985)

### 📈 Hacktivist Threat Trends
- [Cyble — Hacktivists Escalate Critical Infrastructure Attacks In 2025](https://cyble.com/blog/hacktivists-critical-infrastructure-attacks-2025/)
- [GovInfoSecurity — Russian DDoS Groups Frothing After Europe Backs Ukraine](https://www.govinfosecurity.com/blogs/russian-ddos-groups-frothing-after-europe-backs-ukraine-p-3831)

### 📖 Policy & Standards
- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- [IAEA Nuclear Security Series No. 17 — Computer Security at Nuclear Facilities](https://www.iaea.org/publications/10412/computer-security-at-nuclear-facilities)
- [NATO CCDCOE — Cooperative Cyber Defence Centre of Excellence](https://ccdcoe.org/)
- [ENISA — EU Agency for Cybersecurity Threat Landscape](https://www.enisa.europa.eu/topics/cyber-threats)

### 🇰🇷 Korea-related Background
- [Wikipedia — 7.7 DDoS Attack of 2009 (Korean)](https://ko.wikipedia.org/wiki/7%C2%B77_DDoS_%EA%B3%B5%EA%B2%A9)
- [ET News — Muslim hacking group DDoS attack on Korean gov sites (Mar 2025, Korean)](https://www.etnews.com/20250310000215)
- [Boan News — Bank of Korea hit by DDoS on New Year's Day (Korean)](https://m.boannews.com/html/detail.html?idx=125407)
- [The Diplomat — The Iran Crisis Is Fueling South Korea's Drive for Nuclear Energy (Mar 2026)](https://thediplomat.com/2026/03/the-iran-crisis-is-fueling-south-koreas-drive-for-nuclear-energy/)

---

## 📝 Citation

To cite this report, please use:

```bibtex
@techreport{kim2026noname057,
  author      = {Kim, Dennis},
  title       = {NoName057(16) — South Korea Government DDoS Campaign Analysis:
                 Recommendations for Strengthening National Cyber Defense
                 and Offensive Capabilities},
  institution = {Betalabs Threat Intelligence Team},
  year        = {2026},
  month       = {April},
  type        = {TI Alert},
  version     = {1.0}
}
```

General citation format:

> Kim, D. (2026). *NoName057(16) — South Korea Government DDoS Campaign Analysis*. Betalabs TI Team. TI Alert v1.0, 2026-04-18.

---

## ⚖️ License

This document is released under the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.
You are free to share and adapt the material, provided you give **appropriate credit and distribute under the same license**.

---

## ✉️ Contact & Contributions

- **Author**: Dennis Kim (김호광)
- **Affiliation**: CEO, Betalabs Inc.
- **Email**: gameworker@gmail.com
- **GitHub**: [@gameworkerkim](https://github.com/gameworkerkim)
- **Contributing**: Please submit typos, fact-checks, and IoC additions via Issue or PR.

> **🛡️ Disclaimer**: This report is an independent analysis based on open-source intelligence (OSINT) and reflects the personal views of Betalabs and the author. It does not represent any official government position and should not be used as the sole basis for policy decisions. Some items in the list of targeted organizations derive from attacker claims; officially confirmed impact is limited to MOFA.

<div align="center">

**If this report was useful, please ⭐ Star the repository.**

*The NoName057(16) campaign is ongoing. This report will be updated as major events occur.*

</div>
