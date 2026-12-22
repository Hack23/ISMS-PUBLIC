<p align="center">
  <img src="https://hack23.com/icon-192.png" alt="Hack23 Logo" width="192" height="192">
</p>

<h1 align="center">🔭 Hack23 AB — Technology Projection 2026–2046</h1>

<p align="center">
  <strong>🧭 Twenty-Year Hardware, Software and AI Outlook With Stated Uncertainty</strong><br>
  <em>🎯 Published Dates Where They Exist, Confidence Intervals Where They Do Not</em>
</p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Owner-CEO-0A66C2?style=for-the-badge" alt="Owner"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Version-1.1-555?style=for-the-badge" alt="Version"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Effective-2026--12--22-success?style=for-the-badge" alt="Effective Date"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Review-Semi--Annual-orange?style=for-the-badge" alt="Review Cycle"/></a>
</p>

**📋 Document Owner:** CEO | **📄 Version:** 1.1 | **📅 Last Updated:** 2026-12-22 (UTC)  
**🔄 Review Cycle:** Semi-Annual | **⏰ Next Review:** 2027-06-22

---

## 🎯 **Purpose Statement**

**Hack23 AB** builds and maintains software that has to outlive the versions it runs on. This document projects the hardware, software and AI models behind our products from 2026 to 2046, so that lifecycle decisions are made before an end-of-life date forces them.

The first five years rest mostly on published standards, release schedules and support dates. After that there are few commitments from anyone, so this document gives ranges and says how they were derived. A projection without its uncertainty is not evidence.

We publish it for the same reason we publish the rest of our ISMS: customers and auditors can check our reasoning, and correct it.

_— James Pether Sörling, CEO/Founder_

---

## 📌 **Executive Brief**

> **💡 Bottom line:** Hardware will not limit our products in the next 20 years. AI model turnover, framework support and the speed of security patching will. If AI starts to speed up its own development, software and AI change first; chips, networks and power follow years later, because factories, standards and grid connections do not speed up the same way.

### 📊 The projection at a glance

| Domain | 2026 (measured) | 2030 | 2038 | 2046 (80% interval) |
|--------|-----------------|------|------|---------------------|
| **🌐 AWS network, one card** | 1.6 Tbps | 3.2 Tbps | 12.8 Tbps | 51.2 Tbps (12.8–205) |
| **🌐 AWS network, fastest instance** | 6.4 Tbps | 25.6 Tbps | 102 Tbps | 410 Tbps (51–1,640) |
| **🚌 PCIe in shipping servers** | 6.0 | 7.0 | 9.0 | 11.0 (9.0–13.0) |
| **🎮 GPU compute, one package (dense FP4)** | 35 PF | 88 PF | 560 PF | 3.6 EF (0.5–51) |
| **🧠 CPU cores, one AWS Graviton socket** | 192 | 330 | 1,000 | 3,100 (1,000–12,300) |
| **📦 Node.js / Java LTS / PostgreSQL** | 26 / 25 / 19 | 30 / 33 / 23 | 38 / 49 / 31 | 46 / 65 / 39, if cadence holds |
| **🤖 AI models** | Claude 5.x, GPT-6.x, Gemini 4 | About three major generations later | Scenarios only | Scenarios only |

### 🔭 How far ahead the evidence reaches

```mermaid
---
displayMode: compact
---
%%{init: {"themeVariables": {"doneTaskBkgColor": "#4CAF50", "doneTaskBorderColor": "#2E7D32", "activeTaskBkgColor": "#64B5F6", "activeTaskBorderColor": "#1565C0", "taskBkgColor": "#FFC107", "taskBorderColor": "#FFA000", "critBkgColor": "#CE93D8", "critBorderColor": "#7B1FA2", "taskTextColor": "#000000", "taskTextDarkColor": "#000000", "taskTextLightColor": "#000000"}, "gantt": {"barHeight": 26, "fontSize": 13, "leftPadding": 110, "topPadding": 60}}}%%
gantt
    title Evidence tier by year: 📜 Published, 📣 Announced, 📈 Extrapolated, 🔮 Scenario
    dateFormat YYYY
    axisFormat %Y
    tickInterval 24month

    section 🌐 Network
    📜 E1 :done, 2026, 2027
    📈 E3 :2027, 2035
    🔮 E4 :crit, 2035, 2047

    section 🚌 PCIe
    📜 E1 :done, 2026, 2027
    📣 E2 :active, 2027, 2031
    📈 E3 :2031, 2039
    🔮 E4 :crit, 2039, 2047

    section 🎮 GPU, 🧠 CPU
    📜 E1 :done, 2026, 2027
    📣 E2 :active, 2027, 2029
    📈 E3 :2029, 2035
    🔮 E4 :crit, 2035, 2047

    section 💻 Runtimes
    📜 E1 published support :done, 2026, 2031
    📈 E3 :2031, 2035
    🔮 E4 :crit, 2035, 2047

    section 🤖 AI models
    📜 E1 :done, 2026, 2027
    📈 E3 :2027, 2031
    🔮 E4 :crit, 2031, 2047
```

### 🔑 Five messages

1. **AI models are the shortest-lived dependency.** They are replaced in months; runtimes last years. Google withdrew Gemini 4 Argon from its developer API about two months after general availability.
2. **Good-enough AI gets cheap fast; the best AI does not.** The cost of reaching a fixed test score has fallen about 13-fold a year. The cost of running the newest models has risen.
3. **AI is already speeding up AI development, by a disputed amount.** The independent evaluator METR judges that one laboratory, Anthropic, is improving its models about twice as fast as before (plausibly 1.3 to 3 times). Human judgement, computing power and electricity still set the pace.
4. **The Citizen Intelligence Agency (CIA) has our hardest long-term limit.** Its `javax.*` stack depends on Jetty's EE8 support and a Spring line whose open-source support ended in 2024.
5. **Vulnerabilities are growing faster than anyone can patch them all.** About 50% more were published in the first half of 2026 than a year earlier, yet only about 0.24% of them were known to be exploited by mid-year. Choosing the right ones quickly matters more than fixing every one.

### 🧭 Decisions needed

| By | Decision | If we wait |
|----|----------|------------|
| **January 2027** | Move to MCP SDK v2, or accept v1 without promised fixes | Unsupported SDK in the EU Parliament Monitor and the MCP Server |
| **March 2027** | Move the CIA platform to Java 28, and review whether a 7-day limit for critical vulnerabilities is still right | Java 27 support ends; slower response to flaws already under attack |
| **December 2027** | Migrate, rebuild or retire the CIA platform | Less time than the migration may need |

The full list is under [Actions and Review Triggers](#-actions-and-review-triggers).

---

## 🔬 **Method and Confidence**

### 🏷️ Evidence tiers

Every projection carries one of four tiers. The tier describes the evidence, not how much we would like it to be true.

| Tier | Evidence | Typical period | How to use it |
|------|----------|----------------|---------------|
| ![E1 Published][e1] | Approved standard, shipping product or published support date | 2026–2031 | **Commit** to it |
| ![E2 Announced][e2] | Vendor roadmap or draft standard, still able to slip | 2027–2030 | **Plan** for it, allow 12 months of slip |
| ![E3 Extrapolated][e3] | Continuation of an observed cadence, no commitment | 2029–2038 | **Budget** for a range |
| ![E4 Scenario][e4] | No standard, roadmap or product plan exists | 2035–2046 | **Test** the strategy, do not schedule from it |

```mermaid
flowchart TD
    A["📋 Item to project"] --> B{"Approved standard,<br/>product or support date?"}
    B -->|Yes| E1["📜 E1 Published<br/>Use the date"]
    B -->|No| C{"Vendor roadmap<br/>or draft standard?"}
    C -->|Yes| E2["📣 E2 Announced<br/>Allow 12 months slip"]
    C -->|No| D{"Stable cadence and<br/>within about 10 years?"}
    D -->|Yes| E3["📈 E3 Extrapolated<br/>Give an 80% interval"]
    D -->|No| E4["🔮 E4 Scenario<br/>Wide interval, no schedule"]

    classDef start fill:#455A64,stroke:#263238,stroke-width:2px,color:#ffffff
    classDef decision fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#000000
    classDef e1 fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#000000
    classDef e2 fill:#64B5F6,stroke:#1565C0,stroke-width:2px,color:#000000
    classDef e3 fill:#FFC107,stroke:#FFA000,stroke-width:2px,color:#000000
    classDef e4 fill:#CE93D8,stroke:#7B1FA2,stroke-width:2px,color:#000000
    class A start
    class B,C,D decision
    class E1 e1
    class E2 e2
    class E3 e3
    class E4 e4
```

The same four colours are used in every timeline and diagram that shows evidence tiers.

### 📎 Source types

Each section ends with a table of the sources and roadmaps behind it. "Reaches" is the last year that source supports; anything later is our extrapolation.

| Type | Meaning | Weight |
|------|---------|--------|
| 🏛️ **Standard** | Standards body, regulator or official specification | Highest |
| 🏭 **Vendor** | The company's own documentation, roadmap or test | High for dates and support, lower for performance claims |
| 🔬 **Independent** | Research group or tester without a product to sell | High for performance |
| 📰 **Secondary** | Press, analyst or blog reporting on the above | Used where we did not read the original |

### 📐 How the hardware intervals are calculated

Hardware values use one formula, so anyone can reproduce or challenge them:

- **Central** = 2026 value × 2^(t ÷ central doubling time), where t is years after 2026
- **Low** = 2026 value × 2^((t − 1) ÷ slow doubling time)
- **High** = 2026 value × 2^((t + 1) ÷ fast doubling time)

The ±1 year allows for launch timing. Results are rounded, and network values are rounded to standard port rates.

| Metric | 2026 base | Fast | Central | Slow | Basis for the central value |
|--------|-----------|------|---------|------|------------------------------|
| Network card | 1.6 Tbps | 3 y | 4 y | 6 y | Ethernet port rates: 100G in 2010 to 1.6T in 2026 is four doublings in 16 years |
| UltraServer network | 115.2 Tbps | 2 y | 3 y | 5 y | Card growth plus more accelerators per system |
| PCIe | 6.0 | 3 y | 4 y | 6 y | About 3.6 years per doubling from PCIe 3.0 (2010) to 8.0 (2028) |
| GPU compute and memory bandwidth | 35 PF, 19.2 TB/s | 2 y | 3 y | 5 y | [Epoch AI](https://epoch.ai/trends) long-run trend of 2.3 years, slowed for power and process limits |
| CPU cores | 192 | 3.5 y | 5 y | 8 y | Graviton: 64 cores in 2020 to 192 in 2026 is 3.8 years per doubling, slowed likewise |

> **⚠️ Limit of the method:** These are **judgemental 80% intervals**. The doubling-time ranges are our choice, informed by history; they are not a statistical fit. About one outcome in five should fall outside the range, and a change of technology could break the trend altogether.

---

## 🌐 **Network Speed: Fastest Available on AWS**

The metric is the fastest network AWS sells, not what a typical workload gets. "Card" is one Nitro network card, "instance" is the largest bandwidth on one EC2 instance, and "UltraServer" is a rack-scale system sold as one unit.

### 📊 Observed: Elastic Fabric Adapter history

| Period | EFA generation | Per card | Fastest instance at the time |
|--------|----------------|----------|------------------------------|
| 2018–2019 | v1 | 100 Gbps | 100 Gbps (P3dn, C5n) |
| 2020–2021 | v2 | 170 Gbps | 400 Gbps (P4d) |
| 2022–2023 | v3 | 200 Gbps | 3.2 Tbps (P5) |
| 2024–2025 | v4 | 400 Gbps | 6.4 Tbps (P6-B300) |
| 2026 | v5, on Nitro v7 | 1.6 Tbps | 6.4 Tbps (P7n, P7-Rubin) |

EFA v5 quadrupled the card but **not** the fastest instance. A P7n instance reaches 6.4 Tbps with four GPUs; the eight-GPU P7-Rubin also reaches 6.4 Tbps, on EFA v4. An eight-accelerator instance on EFA v5 would reach 12.8 Tbps, but AWS does not list one.

### 📐 The standards behind it

Data crosses five kinds of link between a chiplet and a data centre. Each has its own standards body and its own pace.

```mermaid
flowchart LR
    C["🧩 Chiplet to chiplet<br/><b>UCIe 4.0</b><br/>up to 64 GT/s"] --> M["🧠 Memory in package<br/><b>HBM4</b><br/>2 TB/s per stack"]
    M --> B["🚌 Board<br/><b>PCIe 6.0, CXL</b><br/>256 GB/s, x16"]
    B --> U["🗄️ Rack scale-up<br/><b>NVLink 6, UALink 2.0</b><br/>3.6 TB/s per GPU"]
    U --> E["🌐 Cluster scale-out<br/><b>1.6TbE, UEC 1.1, EFA v5</b><br/>1.6 Tbps per card"]

    classDef chip fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#ffffff
    classDef mem fill:#1565C0,stroke:#0D47A1,stroke-width:2px,color:#ffffff
    classDef board fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#ffffff
    classDef rack fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:#000000
    classDef net fill:#455A64,stroke:#263238,stroke-width:2px,color:#ffffff
    class C chip
    class M mem
    class B board
    class U rack
    class E net
```

| Standard | Body | Status | What it defines | Next step |
|----------|------|--------|-----------------|-----------|
| **802.3dj-2026** | IEEE | Approved 9 December 2026, four years after the project was split out | First 1.6 Tb/s Ethernet; 200 Gb/s per lane; stronger error correction for longer links | Products already shipping |
| **P802.3dv** | IEEE | Project approved 25 September 2026 | 400 Gb/s per lane for 400G, 800G and 1.6T; about 500 m on single-mode fibre, about 1 m on copper | First full draft due July 2027; the draft timeline runs to about the end of 2029 |
| **3.2 Tb/s Ethernet** | IEEE | No project yet | Would add a native 3.2T port | Call for interest requested for January 2027 |
| **CEI-448G** | OIF | Framework November 2025; electrical projects started February 2026 | Electrical signalling that 400G lanes need; PAM4 or PAM6 still open | No completion date published |
| **UEC 1.1** | Ultra Ethernet Consortium | 1.0 in June 2025, 1.1 in October 2026 | Ethernet transport tuned for AI clusters, 100G and 200G lanes | Not announced |
| **UALink 2.0** | UALink Consortium | April 2026; AWS sits on the board | Open alternative to NVLink inside a rack, 200G per lane | Not announced |
| **SRD, used by EFA** | AWS (proprietary) | In production | Multipath transport on AWS's own Nitro cards | EFA v5 is current; no roadmap published |

**Why it matters:** AWS builds its own cards and transport, but on Ethernet lane rates. The IEEE and OIF timetable is therefore the best public guide to when AWS can double again.

### 🔭 Projection

```mermaid
%%{init: {"xyChart": {"width": 820, "height": 380, "titleFontSize": 17}, "themeVariables": {"xyChart": {"backgroundColor": "#ffffff", "titleColor": "#000000", "xAxisLabelColor": "#000000", "xAxisTitleColor": "#000000", "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "xAxisLineColor": "#455A64", "yAxisLineColor": "#455A64", "xAxisTickColor": "#455A64", "yAxisTickColor": "#455A64", "plotColorPalette": "#4CAF50, #2196F3, #D32F2F"}}}}%%
xychart-beta
    title "AWS network card: doublings since 100 Gbps in 2018"
    x-axis [2018, 2022, 2026, 2030, 2034, 2038, 2042, 2046]
    y-axis "Doublings" 0 --> 12
    line [0, 1, 4, 6, 7, 8, 10, 11]
    line [0, 1, 4, 5, 6, 7, 8, 9]
    line [0, 1, 4, 4, 5, 6, 6, 7]
```

🟩 high case · 🟦 central · 🟥 low case. Each step up doubles the speed: 4 is 1.6 Tbps and 9 is 51.2 Tbps.

| Year | IEEE Ethernet standard | Per card | Fastest instance | UltraServer | Tier |
|------|------------------------|----------|------------------|-------------|------|
| **2026** | 1.6TbE (802.3dj, approved December 2026) | 1.6 Tbps | 6.4 Tbps | 115 Tbps | ![E1 Published][e1] |
| **2027** | 1.6TbE; 3.2TbE call for interest | 1.6 (1.6–3.2) | 12.8 (6.4–25.6) | 145 (115–230) | ![E3 Extrapolated][e3] |
| **2028** | 1.6TbE; 400G-per-lane work | 1.6 (1.6–3.2) | 12.8 (6.4–25.6) | 180 (130–330) | ![E3 Extrapolated][e3] |
| **2030** | 3.2TbE in draft or approved | 3.2 (1.6–6.4) | 25.6 (6.4–51) | 290 (175–650) | ![E3 Extrapolated][e3] |
| **2034** | 6.4TbE in draft or approved | 6.4 (3.2–12.8) | 51 (12.8–102) | 730 (300–2,600) | ![E3 Extrapolated][e3] |
| **2038** | 12.8TbE | 12.8 (6.4–25.6) | 102 (25.6–205) | 1,800 (530–10,000) | ![E4 Scenario][e4] |
| **2042** | 25.6TbE | 25.6 (6.4–102) | 205 (25.6–820) | 4,600 (920–42,000) | ![E4 Scenario][e4] |
| **2046** | 25.6–51.2TbE | 51.2 (12.8–205) | 410 (51–1,640) | 11,700 (1,600–167,000) | ![E4 Scenario][e4] |

Values are Tbps with 80% intervals in brackets. The instance figure assumes eight cards, or four in the low case.

**What limits it:**

- **Standards.** The 400G-per-lane project approved in 2026 covers rates up to 1.6TbE and defines no native 3.2TbE port. A 3.2TbE standard before 2030 is therefore unlikely, although AWS can bundle ports earlier: today's 1.6 Tbps card is 2 × 800 Gbps.
- **Copper.** At 400 Gbps per lane and beyond, copper reach becomes impractical around 2030–2032. Growth after that depends on co-packaged optics.
- **Single flows.** One flow between instances is normally limited to 5 Gbps, or 25 Gbps with ENA Express. Headline bandwidth needs many parallel flows.

**What Hack23 will actually use:** general-purpose instances run far below these figures. The largest M9g and C9g instances offer 100 Gbps, and the network-optimised C9gn, in preview, offers up to 600 Gbps. Our web workloads need neither.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [EFA v5](https://aws.amazon.com/blogs/machine-learning/introducing-efav5-nearly-a-decade-of-engineering-in-the-making/), [EC2 P7](https://aws.amazon.com/ec2/instance-types/p7/), [EC2 P6](https://aws.amazon.com/ec2/instance-types/p6/), [EC2 M9g](https://aws.amazon.com/ec2/instance-types/m9g/), [ENA Express](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ena-express.html) | 🏭 Vendor | EFA history, card and instance speeds | 2026 |
| [IEEE 802.3 working group](https://www.ieee802.org/3/), [P802.3dv November 2026 agenda](https://grouper.ieee.org/groups/802/3/dv/public/2611/agenda_3dv_01_2611.pdf) | 🏛️ Standard | 400G-lane timetable, 3.2T call for interest | About 2029 |
| [802.3dj approval](https://convergedigest.com/ieee-approves-802-3dj-2026-standard-for-200g-per-lane-signaling-and-1-6-terabit-ethernet/), [1.6T guide](https://ascentoptics.com/blog/1-6t-standards/), [3.2T overview](https://vexnx.com/blog/800g-1-6t-3-2t-ethernet/) | 📰 Secondary | Scope of 1.6T and 400G lanes, OIF work | 2028 |
| [Ultra Ethernet history](https://ultraethernet.org/specification-history/), [UALink 2.0](https://ualinkconsortium.org/wp-content/uploads/2026/04/UALink-2.0-Specification-PR_FINAL.pdf) | 🏛️ Standard | Cluster and rack interconnects | 2026 |
| [NVLink](https://developer.nvidia.com/blog/nvidia-nvlink-the-scale-up-network-for-ai-factories/) | 🏭 Vendor | Rack scale-up speed | 2027 |

**After 2030 no AWS or IEEE commitment exists.** Those rows are our calculation.

---

## 🚌 **PCI Express Bus Speed**

Bandwidth is the raw figure for a x16 link, both directions combined.

| Generation | Rate | x16 bandwidth | Specification final | In shipping servers | Tier |
|------------|------|---------------|---------------------|---------------------|------|
| **6.0** | 64 GT/s | 256 GB/s | 2022 | 2026 (Graviton5, EPYC Venice) | ![E1 Published][e1] |
| **7.0** | 128 GT/s | 512 GB/s | June 2025 | 2030 (2028–2033); AWS plans it inside Trainium4 in 2027 | ![E2 Announced][e2] |
| **8.0** | 256 GT/s | 1 TB/s | 2028 (draft 0.5 published) | 2034 (2031–2039) | ![E2 Announced][e2] spec, ![E3 Extrapolated][e3] servers |
| **9.0** | 512 GT/s | 2 TB/s | 2032 (2031–2034) | 2038 (2034–2045) | ![E3 Extrapolated][e3] |
| **10.0** | 1,024 GT/s | 4 TB/s | 2036 (2034–2040) | 2042 (2037 to after 2046) | ![E4 Scenario][e4] |
| **11.0** | 2,048 GT/s | 8 TB/s | 2040 (2037–2046) | 2046 (2040 to after 2046) | ![E4 Scenario][e4] |
| **12.0** | 4,096 GT/s | 16 TB/s | 2044 (2040 to after 2046) | After 2046 (from 2043) | ![E4 Scenario][e4] |

```mermaid
%%{init: {"themeVariables": {"doneTaskBkgColor": "#4CAF50", "doneTaskBorderColor": "#2E7D32", "activeTaskBkgColor": "#64B5F6", "activeTaskBorderColor": "#1565C0", "taskBkgColor": "#FFC107", "taskBorderColor": "#FFA000", "critBkgColor": "#CE93D8", "critBorderColor": "#7B1FA2", "taskTextColor": "#000000", "taskTextDarkColor": "#000000", "taskTextLightColor": "#000000"}, "gantt": {"barHeight": 24, "fontSize": 13, "leftPadding": 90}}}%%
gantt
    title From final specification to shipping servers (central estimate)
    dateFormat YYYY-MM
    axisFormat %Y
    tickInterval 24month

    section PCIe 6.0
    📜 2022 to 2026 :done, 2022-01, 2026-06
    section PCIe 7.0
    📣 2025 to 2030 :active, 2025-06, 2030-06
    section PCIe 8.0
    📈 2028 to 2034 :2028-06, 2034-06
    section PCIe 9.0
    📈 2032 to 2038 :2032-06, 2038-06
    section PCIe 10.0
    🔮 2036 to 2042 :crit, 2036-06, 2042-06
    section PCIe 11.0
    🔮 2040 to 2046 :crit, 2040-06, 2046-06
```

### 📐 What each generation changed

| Generation | Final | Signalling | Main change |
|------------|-------|------------|-------------|
| **5.0** | 2019 | NRZ, 32 GT/s | Last generation with two signal levels |
| **6.0** | January 2022 | PAM4, 64 GT/s | Four signal levels, fixed-size packets (FLIT) and forward error correction |
| **7.0** | June 2025 | PAM4, 128 GT/s | Same encoding at twice the rate; optical links supported |
| **8.0** | Expected 2028 | 256 GT/s | Draft 0.5 published; new connector technology under study |

**Standards that build on PCIe:**

- **CXL 4.0** (18 November 2025) uses the PCIe 7.0 physical layer at 128 GT/s and can bundle ports for shared memory. Volume products are not expected before 2027.
- **UCIe 4.0** (12 November 2026) links chiplets inside a package. It adds the first standard on-package memory link, with about 2.5 TB/s per millimetre of die edge.

**Cross-check against the network:** a 1.6 Tbps card moves 200 GB/s in each direction, while a PCIe 6.0 x16 link carries 128 GB/s. The card already needs more than one PCIe 6.0 x16 link. A 3.2 Tbps card needs 400 GB/s: two PCIe 7.0 x16 links or one PCIe 8.0 link. Neither is likely in volume before about 2030, which is why 2030 rather than 2028 is the central estimate for 3.2 Tbps.

Generations 9.0 and later have no published plan. They may arrive as optical links, or be displaced by package-level interconnects.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [PCI-SIG on the 8.0 draft](https://pcisig.com/blog/pcier-80-specification-draft-05-now-available-track-2560-gts-transfer-speeds-2028) | 🏛️ Standard | PCIe 8.0 rate and date | 2028 |
| [PCIe 7.0 final specification](https://www.tomshardware.com/tech-industry/pcie-7-0-spec-finalized-with-up-to-512gb-s-speeds-pci-sig-targets-1tb-s-for-8-0-as-exploration-phase-begins) | 📰 Secondary | PCIe 7.0 details | 2025 |
| [CXL 4.0 guide](https://introl.com/blog/cxl-4-0-infrastructure-planning-guide-ai-memory-pooling-2025), [UCIe 4.0 release](https://gsmglobalnews.com/article/d20261114-sub928-ucie40.html) | 📰 Secondary | Dependent standards | 2027 |
| [Graviton5](https://www.amazon.science/blog/graviton5s-improved-design-increases-speed-and-energy-efficiency-beyond-moores-law), [Trainium4](https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted) | 🏭 Vendor | First AWS use of 6.0 and 7.0 | 2027 |

**Generations 9.0 and later have no source.** They continue the observed pace of 3 to 4 years per generation.

---

## 🎮 **GPU and AI Accelerators**

### 🗺️ Announced roadmaps

| Vendor | 2026 | 2027 | 2028 | 2029–2030 | Tier |
|--------|------|------|------|-----------|------|
| **NVIDIA** | Rubin: 35 PF dense FP4, 288 GB HBM4 | Rubin Ultra (second half) | Feynman, no performance figures published | None published | ![E2 Announced][e2] |
| **AMD** | Instinct MI455X | MI500 series | MI600 series | None published in detail | ![E2 Announced][e2] |
| **AWS** | Trainium3, Trainium3SR (preview) | Trainium4 (second half): 10× FP4 compute, 5× memory bandwidth of Trainium3 | None published | None published | ![E2 Announced][e2] |

NVIDIA says its roadmap is on track. Analysts reported in July 2026 that the Kyber rack for Rubin Ultra would slip to 2028, so we allow 12 months.

### ⏱️ Measured performance

MLPerf Inference is the industry's shared test, with published rules and peer review. These are DeepSeek-R1 results from round 6.1 (16 September 2026), in tokens per second per GPU.

| Test | GB300 (2025) | Rubin (2026, preview) | Gain | Gain per rated watt |
|------|--------------|-----------------------|------|---------------------|
| **Offline** (batch work) | 9,441 | 16,435 | 1.7× | 1.1× |
| **Server** (many users) | 8,291 | 16,332 | 2.0× | 1.2× |
| **Interactive** (fast replies) | 3,521 | 9,066 | 2.6× | 1.6× |

```mermaid
%%{init: {"xyChart": {"width": 820, "height": 340, "titleFontSize": 17}, "themeVariables": {"xyChart": {"backgroundColor": "#ffffff", "titleColor": "#000000", "xAxisLabelColor": "#000000", "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "xAxisLineColor": "#455A64", "yAxisLineColor": "#455A64", "xAxisTickColor": "#455A64", "yAxisTickColor": "#455A64", "plotColorPalette": "#4CAF50"}}}}%%
xychart-beta
    title "DeepSeek-R1 tokens per second per GPU, MLPerf 6.1"
    x-axis ["GB300 offline", "Rubin offline", "GB300 server", "Rubin server", "GB300 interact.", "Rubin interact."]
    y-axis "Tokens per second" 0 --> 18000
    bar [9441, 16435, 8291, 16332, 3521, 9066]
```

- **Speed doubles, efficiency does not.** Rubin is rated at 2,300 W against 1,400 W, so most of the offline gain comes from more power.
- **Paper figures overstate gains.** Real speed-up depends on the workload: NVIDIA reports up to 3.7× on another model, Qwen3-VL.
- **Software matters as much as silicon.** NVIDIA reports up to 1.6× on the same GB300 hardware between rounds 6.0 and 6.1.
- **AMD is close to the previous generation.** A 512-GPU MI355X system is reported at about 5,700 tokens per second per GPU on the same model.

### 📐 Memory standards

Memory bandwidth, not arithmetic, limits most AI inference.

| Standard | Status | Speed | Next step |
|----------|--------|-------|-----------|
| **HBM4** (JEDEC JESD270-4) | Published April 2025, in volume 2026 | 2,048-bit interface, 8 Gb/s per pin, 2 TB/s and up to 64 GB per stack. Vendor parts reach 3.3 TB/s | HBM4E |
| **HBM4E** | Vendor samples only; no JEDEC standard found | 14–16 Gb/s per pin, 3.6–4.0 TB/s per stack | Volume in 2027 |
| **HBM5 to HBM8** | Research roadmap only | See below | 2029 to 2038 |

### 🔭 Projection, one accelerator package

| Year | Compute, dense FP4 | Memory bandwidth | Tier |
|------|--------------------|------------------|------|
| **2026** | 35 PF | 19 TB/s | ![E1 Published][e1] |
| **2027** | 44 PF (35–70) | 24 TB/s (19–38) | ![E2 Announced][e2] |
| **2028** | 56 PF (40–99) | 30 TB/s (22–54) | ![E2 Announced][e2] |
| **2030** | 88 PF (53–200) | 48 TB/s (29–110) | ![E3 Extrapolated][e3] |
| **2034** | 220 PF (92–790) | 120 TB/s (51–430) | ![E3 Extrapolated][e3] |
| **2038** | 560 PF (160–3,200) | 310 TB/s (88–1,700) | ![E4 Scenario][e4] |
| **2042** | 1,400 PF (280–12,700) | 770 TB/s (150–7,000) | ![E4 Scenario][e4] |
| **2046** | 3,600 PF (490–51,000) | 2,000 TB/s (270–28,000) | ![E4 Scenario][e4] |

**Reading the figures:**

- **Precision matters.** NVIDIA's headline 50 PF for Rubin is a sparse inference figure. This table uses the 35 PF dense figure AWS publishes.
- **Memory may grow faster.** A KAIST research roadmap, which is not a vendor plan, has HBM5 in 2029, HBM6 in 2032, HBM7 in 2035 and HBM8 in 2038, reaching 1,024 TB/s per package in 2035. That is above our interval.
- **Power is the likely brake.** The same roadmap puts one package at about 5.9 kW in 2032 and 15.4 kW in 2035, against 2.2 kW for its 2026 reference design.
- **"GPU" may stop being a useful category.** By the 2040s, compute, memory and optics may be sold only as rack-scale systems.

**What it means for Hack23:** we run no GPUs. We buy the result as AI model usage, so falling cost per token matters more to us than peak performance.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [NVIDIA roadmap](https://www.datacenterdynamics.com/en/news/nvidia-updates-data-center-product-roadmap-following-lpu-launch-at-gtc-2026/), [Kyber delay report](https://www.tomshardware.com/pc-components/gpus/nvidias-kyber-rack-for-rubin-ultra-slips-to-2028) | 📰 Secondary | Rubin Ultra and Feynman dates | 2028 |
| [AWS Trainium4](https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted) | 🏭 Vendor | Trainium4 performance | 2027 |
| [NVIDIA on MLPerf 6.1](https://blogs.nvidia.com/blog/vera-rubin-nvl72-mlperf-inference/) | 🏭 Vendor, peer-reviewed test | Gains between generations | 2026 |
| [Per-GPU figures](https://flexicloud.co/blogs/vera-rubin-price-performance-timing), [AMD comparison](https://www.siliconreport.com/best-ai-chips-ranked-inference-2026-4cfa6181) | 📰 Secondary | Tokens per second per GPU, power | 2026 |
| [HBM4 standard](https://www.jedec.org/news/pressreleases/jedec%C2%AE-and-industry-leaders-collaborate-release-jesd270-4-hbm4-standard-advancing) | 🏛️ Standard | Memory bandwidth | 2026 |
| [HBM4E status](https://blog.digitalelectronics.co.in/2026/11/hbm4-explained-bandwidth-base-dies.html) | 📰 Secondary | Vendor samples and dates | 2027 |
| [KAIST memory roadmap](https://aionet.tech/KAIST_HBM_Roadmap.pdf) | 🔬 Independent | HBM5 to HBM8, power per package | 2038 |
| [Epoch AI trends](https://epoch.ai/trends) | 🔬 Independent | Long-run growth rate | Observed to 2026 |

---

## 🧠 **CPU**

### 🗺️ Announced roadmaps

| Vendor | 2026 | 2027 | 2028 | 2030 | Tier |
|--------|------|------|------|------|------|
| **AWS** | Graviton5: 192 cores, 3 nm, PCIe 6.0, DDR5-8800 | None published | None published | None published | ![E1 Published][e1] |
| **AMD** | EPYC Venice (Zen 6): 256 cores | Venice-X | Florence (Zen 7) | Ravenna (Zen 8) | ![E2 Announced][e2] |
| **Intel** | Xeon 6 | Diamond Rapids: 50% more cores than Xeon 6 | Coral Rapids (timing unconfirmed) | None published | ![E2 Announced][e2] |

### ⏱️ Measured performance

**On AWS,** an independent test ran more than 120 benchmarks on instances with 16 virtual CPUs (July 2026):

| Instance | Processor | Speed (Graviton5 = 1.00) | Price per hour, US East | Speed per dollar |
|----------|-----------|--------------------------|--------------------------|------------------|
| **m9g.4xlarge** | AWS Graviton5 | 1.00 | $0.783 | 1.00 |
| **m8a.4xlarge** | AMD EPYC Turin | 1.17 | $0.974 | 0.94 |
| **m8i.4xlarge** | Intel Xeon 6 | 0.84 | $0.847 | 0.78 |
| **m8g.4xlarge** | AWS Graviton4 | 0.77 | $0.718 | 0.84 |

**Whole servers,** two sockets, SPECrate2017 integer (base). AMD supplied the comparison, and the Vera figure is AMD's estimate:

```mermaid
%%{init: {"xyChart": {"width": 820, "height": 340, "titleFontSize": 17}, "themeVariables": {"xyChart": {"backgroundColor": "#ffffff", "titleColor": "#000000", "xAxisLabelColor": "#000000", "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "xAxisLineColor": "#455A64", "yAxisLineColor": "#455A64", "xAxisTickColor": "#455A64", "yAxisTickColor": "#455A64", "plotColorPalette": "#2196F3"}}}}%%
xychart-beta
    title "SPECrate2017 integer base, two sockets"
    x-axis ["EPYC 9996 (2026)", "EPYC 9965 (2024)", "Xeon 6980P (2024)", "Vera (estimate)"]
    y-axis "Score" 0 --> 6000
    bar [5470, 3260, 2510, 1459]
```

- **Graviton5 is the best value of the four,** although AMD is faster per instance. AWS claims up to 25% over Graviton4; the independent test found about 30%.
- **A generation is worth about 1.7× per socket.** EPYC 9996 beats EPYC 9965 by 68%, with 33% more cores and a rating of 600 W.

### 📐 Memory and I/O standards

| Standard | Status | Meaning for servers |
|----------|--------|---------------------|
| **DDR5** | Graviton5 uses DDR5-8800; EPYC Venice supports MRDIMM-12800, up to 1.6 TB/s per socket | Current generation to about 2030 |
| **DDR6** | JEDEC preview 18 November 2026, starting at 12.8 GT/s; no publication date | Products expected 2028–2030 |
| **LPDDR6** (JESD209-6) | Published July 2025 | Low-power servers and devices |
| **PCIe 6.0** | Shipping in Graviton5 and Venice | See the previous section |

### 🔭 Projection, one AWS Graviton socket

| Year | Cores per socket | Per-core performance (2026 = 1.0) | Process node (imec) | Tier |
|------|------------------|-----------------------------------|---------------------|------|
| **2026** | 192 | 1.0 | N3 shipping, N2 ramping | ![E1 Published][e1] |
| **2028** | 250 (210–350) | 1.2 (1.1–1.3) | A14 | ![E2 Announced][e2] |
| **2030** | 330 (250–520) | 1.4 (1.2–1.6) | A10 (2030–2031) | ![E3 Extrapolated][e3] |
| **2034** | 580 (350–1,100) | 1.9 (1.5–2.5) | A7, stacked transistors (from 2033) | ![E3 Extrapolated][e3] |
| **2038** | 1,000 (500–2,500) | 2.5 (1.8–3.9) | A3 | ![E4 Scenario][e4] |
| **2042** | 1,800 (700–5,600) | 3.4 (2.2–6.1) | A2, possible 2D channels (2041) | ![E4 Scenario][e4] |
| **2046** | 3,100 (1,000–12,300) | 4.7 (2.7–9.6) | No roadmap | ![E4 Scenario][e4] |

Per-core performance assumes 8% a year (5–12%). Node dates are imec research targets, not production dates, and products usually follow later.

**What it means for Hack23:** the direction is more cores, with modest gains per core. Software that runs in parallel benefits; single-threaded code barely does. The CIA platform already targets Arm (Graviton) instances, so moving to a new generation is mostly a configuration change.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [Graviton5 design](https://www.amazon.science/blog/graviton5s-improved-design-increases-speed-and-energy-efficiency-beyond-moores-law) | 🏭 Vendor | Cores, memory, cache | 2026 |
| [Phoronix benchmarks](https://www.phoronix.com/review/graviton5-epyc-xeon/10) | 🔬 Independent | Speed and price on AWS | 2026 |
| [Graviton4 comparison](https://gadgetsnow.indiatimes.com/tech-news/amazon-graviton5-and-trainium3-vs-nvidia-amd-and-google-the-2026-chip-report-card/articleshow/136514093.cms), [EPYC Venice launch](https://ecorpit.com/amd-epyc-venice-launch-vs-xeon-6-vera/) | 📰 Secondary | Graviton4 row, SPECrate figures | 2026 |
| [AMD roadmap](https://www.tomshardware.com/pc-components/cpus/amd-reveals-cpu-architecture-roadmap-through-2028-following-zen-6-venice-launch-zen-7-florence-to-debut-in-2028-alongside-diversified-product-family-confirms-zen-8-ravenna-in-development) | 📰 Secondary | Zen 7 and Zen 8 | 2030 |
| [DDR6 preview](https://convergedigest.com/jedec-ddr6-preview-12-8-gts-96-bit-128gb/), [DDR6 timing](https://intuitionlabs.ai/articles/ddr6-explained-speed-architecture) | 📰 Secondary | Next memory generation | 2030 |
| [imec process roadmap](https://www.tomshardware.com/tech-industry/semiconductors/imecs-2026-roadmap-details-0-3nm-nodes-by-2038-cfet-transistors-become-viable-at-0-7nm-company-redefines-moores-law-as-cell-sizes-gain-importance-for-density) | 🔬 Independent, reported by press | Process nodes | 2041 |

---

## 🖥️ **Operating Systems**

| System | Hack23 use | Published support | Next versions | Tier |
|--------|------------|-------------------|---------------|------|
| **Ubuntu 26.04 LTS** | GitHub Actions runners in all six projects | Standard to May 2031, Pro to April 2036, Legacy add-on to April 2041 | 28.04, then every second April | ![E1 Published][e1] |
| **Ubuntu 24.04 LTS** | Previous LTS, for reference | Standard to May 2029, Pro to April 2034 | — | ![E1 Published][e1] |
| **Amazon Linux 2023** | Base of current AWS Lambda runtimes | Standard to 30 June 2027, maintenance to 30 June 2029 | Amazon Linux 2027 | ![E1 Published][e1] |
| **Amazon Linux 2027** | Likely next Lambda base | In preview since September 2026; supported until 2032 | Successor about 2031 (2029–2033) | ![E2 Announced][e2], ![E3 Extrapolated][e3] successor |

**Outlook to 2046:**

- **2027–2032:** post-quantum key exchange becomes the default (Ubuntu 26.04 already enables hybrid exchange), and Rust replaces more core system tools.
- **2033–2038:** most of our code runs in managed services or containers, where the provider patches the operating system. The [year 2038 limit](https://en.wikipedia.org/wiki/Year_2038_problem) on 32-bit time falls on 19 January 2038; old file formats and embedded devices are the remaining risk.
- **2039–2046:** Linux is very likely still the server standard (90–97%). Which distribution leads is open.

GitHub decides when a runner image is retired, and it can do so before Canonical's support ends.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [Ubuntu Pro](https://ubuntu.com/pricing/pro), [endoflife.date](https://endoflife.date/ubuntu) | 🏭 Vendor, 📰 Secondary | Ubuntu support dates | 2041 |
| [Amazon Linux 2027](https://docs.aws.amazon.com/linux/al2027/ug/release-cadence.html) | 🏭 Vendor | Amazon Linux cadence and support | 2032 |
| [POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/) | 🏛️ Standard | Interface shared by Linux and Unix systems | Current edition |

---

## 💻 **Programming Languages and Runtimes**

### 📅 Published lifecycles

| Runtime | Hack23 use | Published end of support | Rule after that | Tier |
|---------|------------|--------------------------|-----------------|------|
| **Node.js 26 LTS** | All five TypeScript projects | 30 April 2029 | One major each April; every release is LTS with 36 months of support from Node.js 27 | ![E1 Published][e1] |
| **Node.js 27** | Tested ahead of release | 30 April 2030 (release 22 April 2027, LTS 20 October 2027) | As above | ![E1 Published][e1] |
| **Java 27 (Temurin)** | CIA runtime | March 2027 | New release every March and September | ![E1 Published][e1] |
| **Java 21 LTS** | CIA source level | Temurin September 2031, Corretto October 2030 | — | ![E1 Published][e1] |
| **Java 25 LTS** | CIA fallback | Temurin September 2033, Corretto October 2032 | LTS every two years: 29 in 2027, 33 in 2029 | ![E1 Published][e1] |
| **TypeScript 7** | Type checking, beside TypeScript 6 | No fixed support dates | Releases every 3–4 months | ![E3 Extrapolated][e3] |

### 📐 The standards behind our languages

These change slowly and are written by several independent parties, which is why they score well below.

| Standard | Status, December 2026 | Rhythm | Where we depend on it |
|----------|------------------------|--------|-----------------------|
| **ECMAScript 2026** (ECMA-262, 17th edition) | Approved 30 June 2026 | Every June | All five TypeScript projects |
| **Java SE** (Java Community Process) | Java 27 current, 28 due March 2027 | Every six months, LTS every two years | CIA |
| **SQL:2023** (ISO/IEC 9075) | Published 2023 | About every 3–7 years | CIA, through PostgreSQL |
| **WebGPU** (W3C) | Candidate Recommendation Draft, 16 November 2026. Not final | Open | Black Trigram |
| **Model Context Protocol** | July 2026 revision | About twice a year | MCP Server, EU Parliament Monitor |

### 🔭 Version projection if today's cadence holds

| End of year | Ubuntu LTS | Node.js | Java LTS | PostgreSQL | ECMAScript | Version uncertainty | Tier |
|-------------|------------|---------|----------|------------|------------|---------------------|------|
| **2026** | 26.04 | 26 | 25 | 19 | ES2026 | None | ![E1 Published][e1] |
| **2028** | 28.04 | 28 | 29 | 21 | ES2028 | ±0–1 release | ![E2 Announced][e2] |
| **2030** | 30.04 | 30 | 33 | 23 | ES2030 | ±1 release | ![E3 Extrapolated][e3] |
| **2034** | 34.04 | 34 | 41 | 27 | ES2034 | ±2 releases | ![E3 Extrapolated][e3] |
| **2038** | 38.04 | 38 | 49 | 31 | ES2038 | ±4 releases | ![E4 Scenario][e4] |
| **2042** | 42.04 | 42 | 57 | 35 | ES2042 | ±6 releases | ![E4 Scenario][e4] |
| **2046** | 46.04 | 46 | 65 | 39 | ES2046 | ±8 releases, or cadence abandoned | ![E4 Scenario][e4] |

The version numbers are arithmetic, not predictions. The more useful question is whether the technology will still be a sensible choice.

### 🧬 Will it still be maintained and recommended?

These are our own estimates. Older technologies with several independent vendors score higher.

| Technology | 2036 | 2046 | Main threat |
|------------|------|------|-------------|
| **SQL and PostgreSQL** | 90–97% | 75–90% | Managed services hiding the engine |
| **JavaScript / web platform** | 95–99% | 80–93% | Interfaces generated on demand by AI |
| **Java / JVM** | 90–97% | 70–88% | Shrinking share of new projects |
| **TypeScript** | 80–92% | 50–75% | Types added to JavaScript itself |
| **Node.js** | 75–90% | 40–65% | Other runtimes such as Deno and Bun |
| **React** | 55–80% | 15–40% | Framework turnover |
| **Vite, Vitest, ESLint, Cypress** | 30–60% | 5–20% | Tool consolidation, as Go and Rust tools show |
| **Model Context Protocol** | 35–65% | 10–30% | Young protocol, changing twice a year |

**TypeScript today:** all five projects run TypeScript 7.0.2 for type checking and a TypeScript 6 compatibility package for tooling. TypeScript 7.1.2 is out, but the current `typescript-eslint` still accepts only versions below 6.1. The two-compiler setup must stay until that changes.

**Languages after 2035:** AI agents already contribute to our code. The likely effect is not a new dominant language but more weight on strict types, fast compilers and good tests, because these are what make generated code verifiable.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [Node.js release schedule](https://github.com/nodejs/Release) | 🏭 Vendor | Node.js dates and yearly cadence | 2030 |
| [endoflife.date](https://endoflife.date/) | 📰 Secondary | Java, PostgreSQL and other support dates | 2033 |
| [ECMA-262](https://ecma-international.org/publications-and-standards/standards/ecma-262/), [WebGPU](https://www.w3.org/TR/webgpu/), [ISO/IEC 9075](https://www.iso.org/standard/76583.html) | 🏛️ Standard | Language and web standards | Current edition |
| [TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) | 🏭 Vendor | TypeScript release rhythm | 2026 |
| [MCP roadmap](https://modelcontextprotocol.io/development/roadmap) | 🏭 Vendor | Protocol direction | 2027 |

The probabilities have **no external source**. They are our judgement.

---

## 🧩 **Hack23 Technology Stack**

### 📚 End-of-life strategies reviewed

All six strategies in the [mandatory EOL documentation](./Vulnerability_Management.md#-mandatory-eol-documentation) were read and compared with each project's build files on 2026-12-22.

| Project | Strategy | Stack in the repository | Limiting factor |
|---------|----------|-------------------------|-----------------|
| **🏛️ Citizen Intelligence Agency** | [EOL Strategy](https://github.com/Hack23/cia/blob/master/End-of-Life-Strategy.md) | Java 27, Spring 5.3.39 (forked), Hibernate 5.6, Vaadin 8.14.4, Jetty 12.1 EE8, PostgreSQL 18 | Move from `javax.*` to Jakarta |
| **📊 CIA Compliance Manager** | [EOL Strategy](https://github.com/Hack23/cia-compliance-manager/blob/main/docs/End-of-Life-Strategy.md) | React 19.3, Vite 8.4, Tailwind 4.3, Chart.js 4.6 | Next React major |
| **🎮 Black Trigram** | [EOL Strategy](https://github.com/Hack23/blacktrigram/blob/main/End-of-Life-Strategy.md) | React 19.3, Three.js 0.188, React Three Fiber 9.8 | WebGL to WebGPU |
| **📰 Riksdagsmonitor** | [EOL Strategy](https://github.com/Hack23/riksdagsmonitor/blob/main/End-of-Life-Strategy.md) | Vite 8.4, D3 7.9, Chart.js 4.6, AI workflows | AI model retirement; repository archived |
| **🇪🇺 EU Parliament Monitor** | [EOL Strategy](https://github.com/Hack23/euparliamentmonitor/blob/main/End-of-Life-Strategy.md) | D3 7.9, Chart.js 4.6, MCP server 1.4, AI workflows | AI model retirement |
| **🔌 European Parliament MCP Server** | [EOL Strategy](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/End-of-Life-Strategy.md) | MCP SDK 1.32.3, Zod 4.6 | MCP SDK v2; repository archived |

The five TypeScript projects also share Node.js 26, TypeScript 6 and 7, Vitest 5.1 and ESLint 10.17.

### 📦 Component projection

| Component | Now | Published lifecycle | 2028–2030 | 2031–2036 | Tier |
|-----------|-----|---------------------|-----------|-----------|------|
| **React** | 19.3 | None; React 18 lost active support when 19 shipped | 20 or 21 | 22–24, or replaced | ![E3 Extrapolated][e3] |
| **Vite** | 8.4 | None; a major about every 9–12 months | 10–13 | Replaced or merged into a larger tool | ![E3 Extrapolated][e3] |
| **Vitest** | 5.1 | None; a major about every 9–11 months | 7–10 | Follows Vite | ![E3 Extrapolated][e3] |
| **ESLint** | 10.17 | Old major ends about 6 months after a new one | 11 or 12 | Native-code tools likely | ![E3 Extrapolated][e3] |
| **Three.js** | 0.188 | None; frequent small releases | WebGPU as the default | WebGL as a legacy path | ![E3 Extrapolated][e3] |
| **MCP TypeScript SDK** | 1.32.3 | v1 fixes for at least 6 months after v2 (27 July 2026) | v2 or v3 | Depends on the protocol | ![E1 Published][e1] floor |
| **PostgreSQL** | 18 | November 2030; Amazon RDS standard support to February 2031 | 21–23 | 24–29 | ![E1 Published][e1] |
| **Spring Framework** | 5.3.39 | Open-source support ended August 2024; commercial to June 2029 | Spring 7 or 8 if migrated | Follows the Jakarta decision | ![E1 Published][e1] |
| **Jetty** | 12.1 | No end date published | EE8 support is the open question | Jakarta only (likely) | ![E3 Extrapolated][e3] |
| **AWS Lambda Node.js 26** | Available since November 2026 | Deprecated 30 April 2029 | `nodejs28.x`, `nodejs30.x` | Yearly runtimes | ![E1 Published][e1] |

### 🗓️ Lifecycle timeline

```mermaid
%%{init: {"themeVariables": {"doneTaskBkgColor": "#4CAF50", "doneTaskBorderColor": "#2E7D32", "taskBkgColor": "#64B5F6", "taskBorderColor": "#1565C0", "critBkgColor": "#EF5350", "critBorderColor": "#B71C1C", "taskTextColor": "#000000", "taskTextDarkColor": "#000000", "taskTextLightColor": "#000000"}, "gantt": {"barHeight": 22, "fontSize": 12, "leftPadding": 120}}}%%
gantt
    title Published support windows 2026–2034
    dateFormat YYYY-MM-DD
    axisFormat %Y

    section Runtimes
    Java 27                      :crit, 2026-09-22, 2027-03-09
    Node.js 26                   :done, 2026-05-05, 2029-04-30
    Node.js 27                   :2027-04-22, 2030-04-30
    Java 21 LTS (Temurin)        :done, 2026-01-01, 2031-09-30
    Java 25 LTS (Temurin)        :done, 2026-01-01, 2033-09-30

    section Platform
    Amazon Linux 2023            :done, 2026-01-01, 2029-06-30
    PostgreSQL 18                :done, 2026-01-01, 2030-11-14
    Ubuntu 26.04 standard        :done, 2026-04-23, 2031-05-29

    section Frameworks
    MCP SDK v1 minimum           :crit, 2026-07-27, 2027-01-27
    Spring 5.3 commercial only   :crit, 2026-01-01, 2029-06-30

    section AI models
    Claude Sonnet 4.6 earliest end :crit, 2026-02-17, 2027-02-17
    Claude Opus 5.5 earliest end   :done, 2026-09-22, 2027-09-22
```

🟥 needs a decision before the bar ends · 🟩 supported today · 🟦 not yet released

**Key Takeaways:**
- Java 27, MCP SDK v1, Spring 5.3 and Claude Sonnet 4.6 each need a decision before their bar ends.
- Between April 2029 and May 2031, Node.js 26, Amazon Linux 2023, PostgreSQL 18 and Ubuntu 26.04 all reach the end of standard support.

### 🏛️ The Citizen Intelligence Agency decision

The CIA strategy is to stay on `javax.*` until the latest JVM can no longer run it, then archive the project. Our estimate for when that limit arrives is **2030 (80% interval 2028–2034)**. The likely cause is loss of framework security fixes, not the JVM itself: Java has a strong record of running old bytecode.

```mermaid
flowchart TD
    L["⏳ javax.* limit<br/>about 2030 (2028–2034)"] --> Q{"🧭 Decide by<br/>December 2027"}
    Q --> M["🔧 Migrate to Jakarta<br/>Keeps the platform and its data model"]
    Q --> R["🏗️ Rebuild in TypeScript<br/>One stack for all projects"]
    Q --> X["📦 Retire as planned<br/>Archive, keep the data available"]
    M --> P["🤖 First: trial migration of one module<br/>by an AI agent, measured"]
    R --> P

    classDef limit fill:#D32F2F,stroke:#B71C1C,stroke-width:2px,color:#ffffff
    classDef decision fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:#000000
    classDef option fill:#1565C0,stroke:#0D47A1,stroke-width:2px,color:#ffffff
    classDef retire fill:#455A64,stroke:#263238,stroke-width:2px,color:#ffffff
    classDef trial fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#000000
    class L limit
    class Q decision
    class M,R option
    class X retire
    class P trial
```

AI agents may make migration much cheaper by 2027–2028. A small, measured trial in 2027 would show whether that is true for this code before the decision is made.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| Six Hack23 end-of-life strategies, linked above, and each project's build files | Internal | What we run today | 2026 |
| [endoflife.date](https://endoflife.date/) | 📰 Secondary | PostgreSQL, Spring, React and Lambda dates | 2033 |
| [MCP SDK status](https://dialmcp.com/blog/mcp-sdk) | 📰 Secondary | End of guaranteed v1 fixes | 2027 |

React, Vite, Vitest, ESLint and Three.js publish **no long-term roadmap**. Their rows extend past release rhythm.

---

## 🤖 **AI Models**

### 🏢 Major providers, December 2026

| Provider | Current models | Recent cadence | Published retirement policy |
|----------|----------------|----------------|-----------------------------|
| **Anthropic** | Opus 5.6, Sonnet 5.6, Haiku 5.5, Fable 5.2; Mythos 5.2 (restricted) | Opus 4 to Opus 5: 14 months, with updates every 1–3 months | At least 60 days' notice; current models not before one year after release |
| **OpenAI** | GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna; GPT-Ada (invitation only) | GPT-5 to GPT-6: 13 months, with updates about monthly | At least 6 months' notice for generally available models |
| **Google** | Gemini 4 Carbon and Neon, Gemini Helium; Titanium (restricted) | Gemini 3 to Gemini 4: 11 months | Varies; Gemini 4 Argon had two weeks' notice on the developer API |
| **Meta** | Muse Spark 1.3, Muse Ember 1.1; open-weight Muse Glimmer | New family in 2026, updated every 1–2 months | Not reviewed |
| **Amazon** | Ergo (open weights), Nova 2 | First Ergo release December 2026 | Set per model in Amazon Bedrock |
| **Mistral (EU)** | Mistral Large 4; Mistral 5 Flash and Nano (preview) | Large 4 in October, first Mistral 5 previews in December | Open weights remain usable after hosted service ends |
| **xAI** | Grok 4.7 | Several updates a year | Not reviewed |

Strong open-weight models also come from China, including Kimi, DeepSeek and Qwen. Using them needs a separate supplier and legal assessment under [Third Party Management](./Third_Party_Management.md).

### ⏱️ Measured performance

Snapshot of 21–22 December 2026, at the highest effort setting published. Scores change daily, so check the live tables before choosing a model.

| Model | Intelligence index | Arena chat score | Arena agent index | Output speed (tokens/s) | Wait for first answer | Price per million tokens, in / out | Cost per index task |
|-------|--------------------|------------------|-------------------|--------------------------|------------------------|-------------------------------------|---------------------|
| **Claude Opus 5.6** | **65** | — | — | 129 | 124 s | $4 / $20 | $11.56 |
| **Claude Fable 5.2** | 62 | 1,506 | **1,449** | 109 | 245 s | $8 / $40 | $32.63 |
| **GPT-6.3 Astra** | 61 | **1,552** | 1,394 | 52 | 173 s | $8 / $40 | $8.06 |
| **Claude Sonnet 5.6** | 59 | — | 1,346 | 169 | 131 s | $2 / $10 | $7.89 |
| **Gemini 4 Neon** | 59 | 1,514 | 1,337 | 131 | 58 s | $3 / $15 | $7.52 |
| **Gemini Helium** | 55 | 1,497 | 1,283 (preliminary) | **241** | **26 s** | $1.50 / $7.50 | $3.80 |
| **GPT-6.2 Sol** | 54 | — | — | 66 | 93 s | $2 / $10 | **$1.14** |

**What each column means:** the intelligence index is from Artificial Analysis and combines nine tests. The two Arena scores come from people comparing or using models on arena.ai, so they measure preference and task outcome, not accuracy. A dash means we have no figure. Artificial Analysis revises its tests, so do not compare these index values with scores published earlier.

```mermaid
%%{init: {"themeVariables": {"quadrant1Fill": "#BBDEFB", "quadrant2Fill": "#C8E6C9", "quadrant3Fill": "#ECEFF1", "quadrant4Fill": "#FFCDD2", "quadrant1TextFill": "#0D47A1", "quadrant2TextFill": "#1B5E20", "quadrant3TextFill": "#455A64", "quadrant4TextFill": "#B71C1C", "quadrantPointFill": "#263238", "quadrantPointTextFill": "#000000"}, "quadrantChart": {"chartWidth": 760, "chartHeight": 560, "pointLabelFontSize": 13, "titleFontSize": 18, "quadrantLabelFontSize": 15}}}%%
quadrantChart
    title Agent quality against cost per task, arena.ai, 22 December 2026
    x-axis "$0.01 a task" --> "$20 a task"
    y-axis "Index 1,050" --> "Index 1,480"
    quadrant-1 Strong and expensive
    quadrant-2 Strong and cheap
    quadrant-3 Basic and cheap
    quadrant-4 Poor value
    "Fable 5.2 Max": [0.92, 0.93]
    "GPT-6.3 Astra Max": [0.79, 0.80]
    "Claude Opus 5.5 Max": [0.87, 0.75]
    "Claude Sonnet 5.6 Max": [0.73, 0.69]
    "GPT-6.3 Astra Medium": [0.57, 0.61]
    "Gemini Helium": [0.62, 0.54]
    "Kimi K3.2 Flash": [0.46, 0.43]
    "GPT-6.1 Terra Medium": [0.38, 0.27]
    "Claude Haiku 5.5": [0.33, 0.14]
    "Muse Ember 1.0": [0.09, 0.12]
```

The cost axis is logarithmic. GPT-6.3 Astra at medium effort scores 1,312 against 1,449 for the leader, at 7% of the cost per task ($0.78 against $11.03), so **the effort setting matters as much as the model**.

**Difficult tests are running out.** Best published scores:

| Test | Measures | Best score | Room left? |
|------|----------|------------|------------|
| **GPQA Diamond** | Graduate-level science | 97% | No |
| **ARC-AGI-2** | Abstract puzzles | 96% | No |
| **FrontierMath, tiers 1–3** | Advanced mathematics | 95% | Little |
| **ARC-AGI-3** | Learning unfamiliar interactive games | 81% | Some |
| **Humanity's Last Exam** | Expert questions in many fields | 55% | Yes |

### 📏 How fast is capability growing?

**Task length.** METR measures the length of task, in skilled human working time, that a model completes half the time. In November 2026 it reported about **40 hours** for GPT-6 Astra (95% interval 13–2,645 hours) and **39 hours** for Claude Opus 5.5 (12–1,253 hours). The doubling time was 3.6 months (2.1–4.9). METR's own simple extrapolation reaches 200 hours in July 2027 and is not a forecast. We do not extend it further, because the uncertainty already spans a factor of 200.

**Overall score.** The Epoch Capabilities Index (ECI) combines many tests. Its frontier has risen by about 14 points a year since late 2024 (90% interval 12–17). We project two cases: today's trend, and twice that pace, which the Forecasting Research Institute calls a "fast year".

```mermaid
%%{init: {"xyChart": {"width": 820, "height": 360, "titleFontSize": 17}, "themeVariables": {"xyChart": {"backgroundColor": "#ffffff", "titleColor": "#000000", "xAxisLabelColor": "#000000", "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "xAxisLineColor": "#455A64", "yAxisLineColor": "#455A64", "xAxisTickColor": "#455A64", "yAxisTickColor": "#455A64", "plotColorPalette": "#7B1FA2, #2196F3"}}}}%%
xychart-beta
    title "Epoch Capabilities Index at year end: measured to 2026, then two cases"
    x-axis [2023, 2024, 2025, 2026, "2027 (E3)", "2028 (E3)"]
    y-axis "ECI score" 110 --> 245
    line [126, 143, 155, 175, 205, 235]
    line [126, 143, 155, 175, 189, 203]
```

🟪 twice the pace (30 points a year) · 🟦 current trend (14 points a year)

The 2026 value is GPT-6.3 Astra. The invitation-only GPT-Ada scored about 178, provisionally. Epoch revised its method in late 2026, so the 20-point rise since 2025 is an indication and not proof of a faster pace.

**Cost.** Two opposite trends matter for our budget:

| What we buy | Trend | $1.00 of work today costs, end of 2027 | End of 2028 | Tier |
|-------------|-------|------------------------------------------|-------------|------|
| **A fixed level of ability** | Falls 5 to 13 times a year | $0.08–0.20 | $0.01–0.04 | ![E3 Extrapolated][e3] |
| **The best model available** | Rose 3 to 18 times a year on benchmark tasks | More, if we always upgrade | More | ![E3 Extrapolated][e3] |

**What it means for Hack23:** choose the cheapest model that passes our own tests for each workflow, and re-test at every review. Always using the newest model means paying the rising curve instead of the falling one.

### 🗺️ Projected AI model roadmap

This table updates the roadmap in the [AI Policy](./AI_Policy.md#projected-ai-model-roadmap), which lists Opus 4.8 as the current model. Generations assume a new major version every 11–14 months, as in 2025–2026, with a range of 10–18 months.

Workflow counts cover all workflow files in the six projects. On 2026-12-22 there were **128**, including 29 compiled AI workflows; 75 of the 128 are in repositories that are not archived. The projection starts from 75.

| Year | Projected workflow definitions | Anthropic | OpenAI | Google | Expected capability | Tier |
|------|-------------------------------|-----------|--------|--------|---------------------|------|
| **2026** | 75 active (128 in total) | Claude 5.x | GPT-6.x | Gemini 4 | ✅ Agents complete software tasks that take a person about a day to a week, at 50% success | ![E1 Published][e1] |
| **2027** | 75–90 | 5.x–6 | 6.x–7 | 4.x–5 | 🔵 Multi-day agent work; direct video and audio understanding in routine use | ![E3 Extrapolated][e3] |
| **2028** | 80–105 | 6–7 | 7–8 | 5–6 | 🟣 Agents run whole maintenance tasks, such as framework migrations, with human approval | ![E3 Extrapolated][e3] |
| **2029** | 85–120 | 6–8 | 7–9 | 6–7 | 🟠 Near-expert analysis in well-checked domains; judgement still needs review | ![E3 Extrapolated][e3] |
| **2030** | 90–140 | 7–9 | 8–10 | 6–9 | 🔴 Pipelines propose and test their own improvements | ![E3 Extrapolated][e3] |
| **2031–2033** | 90–180 | Names not projected | Names not projected | Names not projected | ⚪ Broad, continuous coverage of parliaments; human accountability for publication | ![E4 Scenario][e4] |
| **2034–2037** | Not projected; fewer, broader agents may replace files | — | — | — | ⭐ Depends on the scenario | ![E4 Scenario][e4] |
| **2038–2046** | Not projected | — | — | — | ⭐ Depends on the scenario | ![E4 Scenario][e4] |

**By 2030 for the other providers (![E3 Extrapolated][e3]):** Meta, Amazon, Mistral and xAI are each likely to be two to four generations further on. We expect at least one of the seven to have left the frontier market or been acquired.

### 🔀 Scenarios after 2030

There is no agreed date for artificial general intelligence, or agreed definition. In December 2026 the Metaculus median for a strict definition was August 2030; its November range ran from February 2028 to March 2036. A late-2024 survey of AI researchers put a 50% chance of machines outperforming people at every task at 2042, and at full automation of labour at 2098. We therefore plan with scenarios.

```mermaid
%%{init: {"themeVariables": {"pie1": "#2196F3", "pie2": "#CE93D8", "pie3": "#B0BEC5", "pieSectionTextColor": "#000000", "pieStrokeColor": "#ffffff", "pieOuterStrokeColor": "#455A64", "pieOpacity": "1"}}}%%
pie showData
    title Planning weights for 2036 (midpoints, %)
    "Steady growth" : 50
    "Transformative" : 25
    "Plateau" : 25
```

| Scenario for 2036 | Planning weight | What it looks like | Speed of innovation | Response |
|-------------------|-----------------|--------------------|---------------------|----------|
| **📉 Plateau** | 20–30% | Power, cost or data limits slow progress; models become cheap commodities | Baseline case below | Favour open-weight and EU-hosted models; compete on domain knowledge |
| **🚶 Steady growth** | 45–55% | Agents do most routine engineering and analysis under human control | Baseline to moderate | Current strategy; invest in verification and audit trails |
| **🚀 Transformative** | 20–30% | Systems outperform experts in most cognitive work | Strong | Value shifts to accountability, trust and independent assurance |

Weights are our judgement and will be revisited at each review.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations), [OpenAI](https://developers.openai.com/api/docs/deprecations) and [Gemini](https://ai.google.dev/gemini-api/docs/deprecations) deprecation pages | 🏭 Vendor | Retirement dates and notice periods | 2027 |
| [Provider overview](https://www.university-365.com/post/the-ai-model-market-december-2026), [Gemini 4 Argon retirement](https://www.versaedits.com/article/google-retires-gemini-4-argon-december) | 📰 Secondary | Current models | 2026 |
| [Arena chat](https://arena.ai/leaderboard/text) and [Arena agent](https://arena.ai/leaderboard/agent) leaderboards | 🔬 Independent | Human preference, task cost | 22 December 2026 |
| [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models) | 🔬 Independent | Index, speed, price | 22 December 2026 |
| [Epoch index trend](https://epoch.ai/data-insights/eci-frontier-trend), [index listing](https://www.benchleader.com/benchmarks/epoch_eci) | 🔬 Independent, 📰 Secondary | Capability growth | 2026 |
| [Benchmark overview](https://browsewiz.com/blog/the-frontier-of-intelligence-comparing-top-generative-ai-models-in-2025), [Humanity's Last Exam scores](https://llmmodels.org/benchmarks), [GPT-Ada system card](https://deploymentsafety.openai.com/gpt-ada) | 📰 Secondary, 🏭 Vendor | Best test scores | 2026 |
| [Epoch on price](https://epoch.ai/publications/the-plunging-price-of-thought), [MIT on price](https://arxiv.org/html/2511.23455v2) | 🔬 Independent | Cost trends | 2026 |
| [METR task lengths](https://thediaryofai.com/research/metr-ai-time-horizons-doubling-update/), [AGI forecasts](https://systemdesignsimple.com/when-will-agi-happen/) | 📰 Secondary | Task length and long-range forecasts | 2036 and later |

**No provider publishes a roadmap beyond about one year.** Generation numbers after 2027 are extrapolated from release rhythm.

---

## 🚀 **AI-Driven Innovation Speed and Recursive Self-Improvement**

Recursive self-improvement means AI systems that help build better AI systems, which then help more. This section asks what that would do to every projection in this document.

> **💡 In short:** the loop is real but not closed. AI does a growing share of the work, while people still set direction and judge results. If the loop tightens, our software and AI projections move most. Our hardware intervals already cover a moderate speed-up, but not a strong one.

### 🔄 How the loop works

```mermaid
flowchart TD
    HU["👤 People: goals, judgement,<br/>safety approval"] --> AG
    CL["🏭 Massive clusters<br/>up to 1.2 GW at one site"] --> AG["🤖 AI agents at scale<br/>tens of thousands in parallel"]
    AG --> SW["💻 Better algorithms,<br/>training code and kernels"]
    AG --> HW["🎮 Better chips,<br/>networks and data centres"]
    SW -->|"Fast loop: weeks to months"| MO["🧠 Stronger AI model"]
    HW -->|"Slow loop: 2 to 5 years"| CL
    MO --> AG
    LI["🧱 Limits: power, factories,<br/>standards, experiments"] --> HW

    classDef cluster fill:#1565C0,stroke:#0D47A1,stroke-width:2px,color:#ffffff
    classDef agent fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#ffffff
    classDef fast fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#000000
    classDef slow fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:#000000
    classDef human fill:#455A64,stroke:#263238,stroke-width:2px,color:#ffffff
    classDef limit fill:#D32F2F,stroke:#B71C1C,stroke-width:2px,color:#ffffff
    class CL cluster
    class AG,MO agent
    class SW fast
    class HW slow
    class HU human
    class LI limit
```

There are two loops. The **software loop** needs only computing time, so it can turn in weeks. The **hardware loop** passes through factories, standards and power grids, so it takes years.

### 🔍 What the evidence shows today

| Finding | Figure | Who says so | Strength |
|---------|--------|-------------|----------|
| Anthropic improves its models faster than before October 2025 | About 2×, plausibly 1.3–3×; most of it attributed to AI | METR, with inside access | 🔬 Independent, but Anthropic redacted most of the key evidence |
| Public models from all developers | No strong acceleration or slowdown yet | METR, November 2026 | 🔬 Independent |
| Drastic acceleration within two years | Cannot be ruled out on public evidence | METR, November 2026 | 🔬 Independent |
| AI leads a quarter of AI research work at Anthropic | 26% in August 2026, under 1% in February; none fully autonomous | Anthropic | 🏭 Self-reported |
| OpenAI agents finish 2–4 hour research tasks unaided | 46%, up from 23% in March 2026 | OpenAI | 🏭 Self-reported |
| GPT-Ada reaches OpenAI's "High" level for AI self-improvement | Also "Critical" for cybersecurity | OpenAI system card, 21 December 2026 | 🏭 Self-reported |
| AI-assisted chip design | OpenAI's Jalapeño: nine months from first design code to tape-out. Broadcom did most of the physical design | OpenAI, in IEEE Spectrum; an outside expert called the pace "likely best in class today" | 🏭 Self-reported |
| AI improves its own training | AlphaEvolve made one Gemini kernel 23% faster, cutting training time by 1% | Google DeepMind | 🏭 Self-reported |
| AI in materials science | Median speed-up of 6× in studies that had a baseline; only about 40% had one | Review of automated laboratories | 🔬 Independent |
| Research judgement | Models still trail experts when feedback is slow or unclear | METR | 🔬 Independent |

**Experts disagree about what comes next:**

- **Faster.** An Anthropic working paper (December 2026) finds that its index would exceed 300, from 186 today, by the end of 2028 in 69% of the cases it modelled, if nobody slows development. Forethought puts about 60% on three years of progress fitting into one, once AI research is fully automated.
- **Slower.** A 2025 economic study using data from four laboratories found that if progress depends on large experiments, more AI researchers without more computing power would add almost nothing. Its other model gave the opposite result.
- **Forecast.** A panel of AI models run by the Forecasting Research Institute gives 36% for a "fast year" by the end of 2027 and 61% by the end of 2030. These are machine forecasts; human ones are planned.

### 🏭 Massive clusters: the engine of the loop

Clusters matter twice. They train the models, and they run the agents and experiments that improve them.

```mermaid
%%{init: {"xyChart": {"width": 860, "height": 400, "titleFontSize": 17}, "themeVariables": {"xyChart": {"backgroundColor": "#ffffff", "titleColor": "#000000", "xAxisLabelColor": "#000000", "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "xAxisLineColor": "#455A64", "yAxisLineColor": "#455A64", "xAxisTickColor": "#455A64", "yAxisTickColor": "#455A64", "plotColorPalette": "#FF9800"}}}}%%
xychart-beta horizontal
    title "Largest AI sites, megawatts: running in 2026, then planned"
    x-axis ["Meta Prometheus, 2026", "AWS New Carlisle, 2026", "Colossus 2, 2026", "Colossus 2, 2027", "AWS New Carlisle, 2028", "Meta Hyperion, 2029", "Fairwater Wisconsin, 2030"]
    y-axis "Megawatts" 0 --> 2500
    bar [833, 1037, 1246, 1776, 1925, 2064, 2347]
```

| Measure | Value | Trend | Tier |
|---------|-------|-------|------|
| **Largest site** (Colossus 2, SpaceXAI) | 1,246 MW, about 1.5 million H100 equivalents | 1,776 MW projected for early 2027 | ![E2 Announced][e2] |
| **Largest AWS site** (New Carlisle, for Anthropic) | 1,037 MW, about 818,000 H100 equivalents | 1,925 MW and 1.7 million projected for early 2028 | ![E2 Announced][e2] |
| **Largest AWS cluster design** (UltraCluster 3.0) | Up to 1 million Trainium chips in one network | Ten times the previous generation | ![E1 Published][e1] |
| **New AI computing power added per quarter, worldwide** | 6.3 million H100 equivalents in Q2 2026 | 2.5× a year; doubles every 9 months | ![E3 Extrapolated][e3] |
| **Computing power used to train a leading model** | — | 5× a year since 2020 | ![E3 Extrapolated][e3] |
| **Largest site projected for 2030** (Fairwater Wisconsin, Microsoft) | 2,347 MW, about 7.1 million H100 equivalents | Twice today's largest site by power, nearly five times by computing power | ![E2 Announced][e2] |

An H100 equivalent is the paper performance of one NVIDIA H100, a 2022 accelerator. Site figures and projections are Epoch AI estimates from satellite images, permits and company statements. Epoch covers about 45% of the world's AI computing power, so larger sites could exist.

### 🧱 What AI can and cannot speed up

```mermaid
flowchart LR
    A["💡 Idea and<br/>simulation"] --> B["✏️ Design<br/>and code"]
    B --> C["🧪 Test and<br/>verify"]
    C --> D["📜 Agree a<br/>standard"]
    D --> E["🏭 Build and<br/>manufacture"]
    E --> F["⚡ Power and<br/>connect"]
    F --> G["👥 Adopt<br/>and trust"]

    classDef fast fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#000000
    classDef mid fill:#FFC107,stroke:#FFA000,stroke-width:2px,color:#000000
    classDef slow fill:#D32F2F,stroke:#B71C1C,stroke-width:2px,color:#ffffff
    class A,B fast
    class C,G mid
    class D,E,F slow
```

🟩 speeds up a lot · 🟨 speeds up in part · 🟥 hardly speeds up

The slow steps have measured durations:

| Step | Observed time | Why AI helps little |
|------|---------------|---------------------|
| **Ethernet standard** | Four years for 802.3dj | Competing companies have to agree |
| **PCIe specification to servers** | About four years for PCIe 6.0 | Silicon, testing and certification |
| **AI chip, first idea to first silicon** | Under 20 months for Jalapeño | About six months of that was between tape-out and working chips |
| **Grid connection, United States** | Median 61 months for power projects completed in 2025 | Permits, construction and queues |
| **Large substation transformer** | More than 160 weeks | Factory capacity |

### 🌍 Impact in every area

| Area | What AI already speeds up | What still sets the pace | Effect on our projection |
|------|---------------------------|--------------------------|--------------------------|
| **🌐 Network** | Signal modelling and traffic scheduling; no public measurement of the gain found | IEEE agreement, optics production | Demand from AI clusters pulls speed up more than AI design does. 3.2 Tbps cards possible in 2029 instead of 2030 |
| **🚌 PCIe** | Simulation and verification of links | PCI-SIG's three-year rhythm, connector and board physics | Smallest effect. More risk of being bypassed by NVLink, UALink or UCIe |
| **🎮 GPU** | Design, circuit optimisation, inference software (up to 1.6× on the same chips in one MLPerf round) | Factories, memory supply, power | More specialised chips, more often. Upper half of our interval becomes likelier |
| **🧠 CPU** | The same design tools; AMD is evaluating AI agents for chip debugging | Process nodes, memory standards | Faster custom Arm generations; AWS benefits as its own designer |
| **🖥️ Operating systems** | Finding and fixing flaws, rewriting C code in Rust | Long-term support promises, hardware certification | Same LTS rhythm, many more patches between releases |
| **💻 Languages** | Compilers, migration between versions, test writing | Standards committees, trust in old code | Version numbers unchanged. Switching language gets cheaper, so loyalty weakens |
| **🧩 Hack23 stack** | Dependency upgrades, framework migration, tests | One person's review time | CIA migration may become affordable. Framework turnover speeds up |
| **🤖 AI models** | AI research itself: about 2× at one laboratory | Computing power, judgement, safety approval | Largest effect. Major versions every 6–9 months instead of 11–14 in the fast case |
| **🔐 Security** | Finding flaws, for both attackers and defenders | Patch testing and deployment | Shorter patch windows; earlier review of cryptography dates |

### 🧮 How the projections change

We split each area's work into a part AI can speed up and a part it cannot. Even infinitely fast design cannot shorten the second part, which gives each area a hard ceiling.

- **Baseline:** today's trend, including the help AI already gives.
- **Moderate:** the AI-sensitive part runs 2× faster from 2028.
- **Strong:** 2× from 2028, then 10× from 2030.

| Area | Share AI can speed up | Ceiling on overall speed | 2046 baseline reached in: moderate | Strong | 2046 value: baseline | Moderate | Strong |
|------|------------------------|--------------------------|------------------------------------|--------|----------------------|----------|--------|
| **🚌 PCIe** | 30% | 1.4× | 2043 | 2041 | 11.0 | 11.0–12.0 | 12.0–13.0 |
| **🌐 Network card** | 35% | 1.5× | 2043 | 2041 | 51 Tbps | 100 Tbps | 200 Tbps |
| **🧠 CPU cores** | 45% | 1.8× | 2042 | 2039 | 3,100 | 6,300 | ⚠️ 15,000 |
| **🎮 GPU compute** | 50% | 2.0× | 2042 | 2038 | 3.6 EF | 14 EF | ⚠️ 85 EF |
| **💻 Software stack** | 70% | 3.3× | 2040 | 2036 | 20 years of change | 30 years | 48 years |
| **🤖 AI models** | 75% | 4.0× | 2039 | 2035 | 20 years of change | 31 years | 54 years |

⚠️ is above the 80% interval in this document. All values are ![E4 Scenario][e4].

```mermaid
%%{init: {"xyChart": {"width": 820, "height": 380, "titleFontSize": 17}, "themeVariables": {"xyChart": {"backgroundColor": "#ffffff", "titleColor": "#000000", "xAxisLabelColor": "#000000", "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "xAxisLineColor": "#455A64", "yAxisLineColor": "#455A64", "xAxisTickColor": "#455A64", "yAxisTickColor": "#455A64", "plotColorPalette": "#7B1FA2, #FF9800, #1565C0, #9E9E9E"}}}}%%
xychart-beta
    title "Strong case: years of today's progress completed since 2026"
    x-axis [2026, 2028, 2030, 2034, 2038, 2042, 2046]
    y-axis "Years of progress" 0 --> 60
    line [0, 2, 5, 18, 30, 42, 54]
    line [0, 2, 5, 12, 19, 26, 34]
    line [0, 2, 4, 10, 15, 21, 26]
    line [0, 2, 4, 8, 12, 16, 20]
```

🟪 AI models · 🟧 GPU · 🟦 PCIe · ⬜ baseline (grey)

**Reading the table:**

- **The moderate case stays inside our intervals.** We therefore keep the central values and do not raise them.
- **The strong case breaks two of them,** GPU and CPU. Power would probably stop that first: 85 EF in one package is not credible with any known technology.
- **The gap between software and hardware widens.** In the strong case AI changes about twice as fast as PCIe. Architecture that assumes today's balance will age badly.
- **A break beyond this is possible.** If robots also automate factories and construction, the fixed part shrinks and none of these ceilings hold. We have no basis for dates.

> **⚠️ Limit of the method:** the shares are our judgement. The best check is Jalapeño, where design took nine of roughly 22 months from first code to planned deployment at the end of 2026, or about 40%. The 10× figure is an assumption for stress-testing, not a forecast.

### 🛡️ What it means for Hack23

| Effect | Evidence | Response |
|--------|----------|----------|
| **More vulnerabilities** | 35,364 published in the first half of 2026, up about 50% on a year earlier. 85 of them, 0.24%, were known to be exploited by mid-year | Automate triage by reachability; keep dependencies few |
| **A split between fast and slow attackers** | Mandiant's average is seven days *before* the patch, because it includes zero-days. Of flaws first exploited after a patch in 2026, a third were hit within 30 days and the median was 116 days | Treat flaws already under attack as emergencies. Review the 7-day limit in [Vulnerability Management](./Vulnerability_Management.md), where our average repair time is already 24 hours |
| **Review becomes the bottleneck** | AI writes more code than one person can read | Stronger automated tests, and human approval kept for release, security and publication |
| **Cheaper migration** | AI agents handle multi-day software tasks | Test on one CIA module before the December 2027 decision |
| **Shorter model life** | Updates every 1–3 months | Name a fallback model and keep our own test set for each workflow |
| **Restricted frontier models** | GPT-Ada and Mythos are by invitation only | Do not plan on access to the strongest models |

### 🚦 Signals to watch

| Signal | Today | Change the plan when |
|--------|-------|----------------------|
| **Epoch index, 12-month rise** | About 14 a year on trend | 30 points or more in any 12 months |
| **AI research done with no human lead** | None reported at Anthropic | Any laboratory shows it, independently checked |
| **METR task-length doubling** | 3.6 months | Under 2 months at two updates in a row |
| **Chip design, first code to tape-out** | Nine months (Jalapeño) | Under four months on a shipping product |
| **PCIe or Ethernet generation** | 3–4 years | Under 2.5 years |
| **Largest AI site** | 1.2 GW | Above 3 GW before 2030 |

The first signal moves software and AI dates only. Hardware dates should change only when one of the last three does.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [METR assessment of Anthropic](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/), [METR capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) | 🔬 Independent | Measured acceleration and its limits | 2027 |
| [Forecasting Research Institute review](https://forecastingresearch.org/research/recursive-self-improvement) | 🔬 Independent | Evidence review and forecasts | 2030 |
| [Anthropic on the pace of AI](https://www.anthropic.com/institute/measuring-pace-of-ai-development), [Anthropic working paper](https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf) | 🏭 Vendor | AI share of research, model of acceleration | 2028 |
| [GPT-Ada system card](https://deploymentsafety.openai.com/gpt-ada), [Evidence summary](https://www.ripae.com/insights/ai-recursive-self-improvement-evidence/) | 🏭 Vendor, 📰 Secondary | OpenAI figures | 2028 |
| [Compute bottleneck study](https://arxiv.org/html/2507.23181v2), [Forethought analysis](https://web.archive.org/web/20260219043451/https://www.forethought.org/research/how-quick-and-big-would-a-software-intelligence-explosion-be) | 🔬 Independent | Arguments for slower and faster progress | Not dated |
| [Jalapeño results](https://openai.com/index/jalapeno-first-results/), [Jalapeño design in IEEE Spectrum](https://spectrum.ieee.org/llms-for-chip-design), [Synopsys and AMD](https://news.synopsys.com/2026-07-27-Synopsys-Advances-Agentic-AI-Chip-Design-with-AMD-and-Microsoft), [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | 🏭 Vendor, 📰 Secondary | AI in chip design and training | 2026 |
| [Automated laboratory review](https://www.eurekalert.org/news-releases/1155365) | 🔬 Independent | Speed-up in materials science | 2026 |
| [Epoch data centres](https://epoch.ai/data/ai-data-centers), [new computing capacity](https://epoch.ai/data-insights/ai-computing-capacity-additions-doubling), [Epoch trends](https://epoch.ai/trends) | 🔬 Independent | Cluster size and growth | 2030 |
| [Trainium3 UltraClusters](https://www.aboutamazon.com/news/aws/trainium-3-ultraserver-faster-ai-training-lower-cost) | 🏭 Vendor | AWS cluster size | 2026 |
| [Grid and equipment waits](https://jasonagee.substack.com/p/the-global-ai-data-center-build-pipeline) | 📰 Secondary | Power limits | 2031 |
| [Vulnerability counts and exploitation](https://safeguard.sh/resources/blog/ai-is-finding-vulnerabilities-faster-than-we-can-patch), [Time to exploit after a patch](https://rootevidence.com/blog-posts/the-defender-window-is-longer-than-you-think/) | 📰 Secondary, 🏭 Vendor | Security effects; both publishers sell security products | 2026 |

---

## ⚖️ **Dates Set by Regulation and Cryptography**

| Date | Event | Relevance | Tier |
|------|-------|-----------|------|
| **2 December 2027** | EU AI Act high-risk rules apply to stand-alone systems (Annex III) | Confirm our AI uses stay outside high-risk categories | ![E1 Published][e1] |
| **11 December 2027** | EU Cyber Resilience Act applies in full | Assess our role; manufacturers must support products for at least five years in most cases | ![E1 Published][e1] |
| **End of 2030** | NIST deprecates RSA and elliptic-curve algorithms; EU target for high-risk uses | Hybrid post-quantum key exchange in place, per the [Cryptography Policy](./Cryptography_Policy.md) | ![E1 Published][e1] |
| **End of 2035** | NIST disallows the same algorithms; EU target for medium-risk uses | Post-quantum signatures throughout | ![E1 Published][e1] |
| **19 January 2038** | 32-bit Unix time overflows | Check old data formats and dependencies | ![E1 Published][e1] |

On 3 December 2026 NIST said a more aggressive timeline will follow soon, so treat 2030 as the latest date and not the target.

If AI speeds up mathematics as it has speeded up coding, cryptographic assumptions could weaken earlier than planned. That is a further reason to finish early. No published evidence shows it happening to the algorithms we use.

### 📎 Sources and roadmap basis

| Source | Type | Supports | Reaches |
|--------|------|----------|---------|
| [European Commission on the AI Act](https://digital-strategy.ec.europa.eu/en/news/ai-omnibus-enters-force) | 🏛️ Standard | AI Act dates | 2027 |
| [Cyber Resilience Act guide](https://tuxcare.com/blog/cyber-resilience-act-compliance/) | 📰 Secondary | Cyber Resilience Act dates | 2027 |
| [NIST IR 8547 summary](https://postquantum.com/security-pqc/nist-ir-8547-final/), [EU post-quantum roadmap](https://brandefense.io/pqc/compliance/eu-pqc-roadmap/) | 📰 Secondary | Cryptography deadlines | 2035 |

---

## ✅ **Actions and Review Triggers**

### 📅 Planned decisions

| By | Action | Project | Reason |
|----|--------|---------|--------|
| **January 2027** | Decide on migration to MCP SDK v2 | MCP Server, EU Parliament Monitor | v1 fixes are only promised to late January 2027, and v1 will not support the July 2026 protocol |
| **January 2027** | Confirm that deployed host images use an Ubuntu LTS in standard support | CIA | The image is set by a deployment parameter, outside the EOL strategy |
| **February 2027** | Replace Claude Sonnet 4.6 in the translation workflow, if it still runs | Riksdagsmonitor | Can be retired from 17 February 2027 |
| **March 2027** | Move to Java 28 | CIA | Java 27 support ends |
| **March 2027** | Review the 7-day limit for critical vulnerabilities, and consider a shorter one for flaws already under attack | All | Those flaws cannot wait a week, and our average repair time is already 24 hours |
| **June 2027** | Trial an AI-led Jakarta migration of one module and record cost and defects | CIA | Evidence for the December 2027 decision |
| **June 2027** | Build a small test set and name a fallback model for each AI workflow | EU Parliament Monitor, Riksdagsmonitor | Lets us change model quickly and pick the cheapest that passes |
| **September 2027** | Move AI workflows off Opus 5.5 | EU Parliament Monitor, Riksdagsmonitor | Can be retired from 22 September 2027 |
| **December 2027** | Choose migrate, rebuild or retire | CIA | Leaves 1–3 years before the estimated limit |
| **October 2028** | Move to Node.js 28 | All TypeScript projects | Six months before Node.js 26 ends |
| **June 2029** | Be off Amazon Linux 2023 | Lambda workloads | Maintenance ends |
| **December 2030** | Hybrid post-quantum key exchange everywhere | All | NIST and EU dates |
| **February 2031** | Be off PostgreSQL 18 | CIA | Amazon RDS standard support ends |

AI workflows run through GitHub Copilot, which can withdraw a model on its own schedule.

### 🔔 Triggers for an early review

- A listed provider retires a model we use, or changes its notice period
- NIST publishes its revised post-quantum timeline
- A runtime vendor changes its release cadence or support length
- `typescript-eslint` supports TypeScript 7
- Jetty publishes an end date for EE8 support
- AWS releases a new EFA generation, or an instance above 6.4 Tbps
- An observed value falls outside its 80% interval
- Any signal in the [innovation speed table](#-signals-to-watch) crosses its limit

### 🎯 Checking our own accuracy

At each review, compare the previous projections with what happened and record the share that fell inside the 80% interval. If it is well below 80%, widen the intervals before updating the central values.

---

## 📚 Related Documents

### 🎯 **Strategy and Governance**
- **[🎯 Information Security Strategy](./Information_Security_Strategy.md)** — AI-first strategy and long-term outlook
- **[🔐 Information Security Policy](./Information_Security_Policy.md)** — Overall governance framework
- **[🤖 AI Policy](./AI_Policy.md)** — AI governance and annual model evaluation
- **[🛡️ OWASP LLM Security Policy](./OWASP_LLM_Security_Policy.md)** — Controls for AI models and agents

### 🔄 **Lifecycle and Operations**
- **[🔍 Vulnerability Management](./Vulnerability_Management.md)** — EOL requirements and tracking matrix
- **[🛠️ Secure Development Policy](./Secure_Development_Policy.md)** — Development and dependency standards
- **[🔓 Open Source Policy](./Open_Source_Policy.md)** — Open-source component governance
- **[📝 Change Management](./Change_Management.md)** — Control of upgrades and migrations
- **[💻 Asset Register](./Asset_Register.md)** — Systems and services in scope

### 📉 **Risk and Suppliers**
- **[📉 Risk Register](./Risk_Register.md)** — Technology and supplier risks
- **[🤝 Third Party Management](./Third_Party_Management.md)** — Cloud and AI supplier assessment
- **[🔒 Cryptography Policy](./Cryptography_Policy.md)** — Post-quantum roadmap
- **[🌐 Network Security Policy](./Network_Security_Policy.md)** — AWS network controls
- **[🏷️ Classification Framework](./CLASSIFICATION.md)** — Impact and classification levels

---

**📋 Document Control:**  
**✅ Approved by:** James Pether Sörling, CEO  
**📤 Distribution:** Public  
**🏷️ Classification:** [![Confidentiality: Public](https://img.shields.io/badge/C-Public-lightgrey?style=flat-square)](./CLASSIFICATION.md#confidentiality-levels)  
**📅 Effective Date:** 2026-12-22  
**⏰ Next Review:** 2027-06-22  
**🎯 Framework Compliance:** [![ISO 27001](https://img.shields.io/badge/ISO_27001-2022_Aligned-blue?style=flat-square&logo=iso&logoColor=white)](./CLASSIFICATION.md) [![NIST CSF 2.0](https://img.shields.io/badge/NIST_CSF-2.0_Aligned-green?style=flat-square&logo=nist&logoColor=white)](./CLASSIFICATION.md) [![CIS Controls](https://img.shields.io/badge/CIS_Controls-v8.1_Aligned-orange?style=flat-square&logo=cisecurity&logoColor=white)](./CLASSIFICATION.md) [![AWS Well-Architected](https://img.shields.io/badge/AWS-Well_Architected-orange?style=flat-square&logo=amazon-aws&logoColor=white)](./CLASSIFICATION.md)

<!-- Evidence tier badges -->
[e1]: https://img.shields.io/badge/%F0%9F%93%9C_E1-Published-4CAF50?style=flat-square "E1 Published: approved standard, shipping product or support date"
[e2]: https://img.shields.io/badge/%F0%9F%93%A3_E2-Announced-64B5F6?style=flat-square "E2 Announced: vendor roadmap or draft standard"
[e3]: https://img.shields.io/badge/%F0%9F%93%88_E3-Extrapolated-FFC107?style=flat-square "E3 Extrapolated: observed cadence continues"
[e4]: https://img.shields.io/badge/%F0%9F%94%AE_E4-Scenario-CE93D8?style=flat-square "E4 Scenario: no standard, roadmap or product plan"
