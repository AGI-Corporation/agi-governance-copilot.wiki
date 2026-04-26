# Public Goods Funding: Quadratic Grants & Impact Finance 🌱💰

> **"The measure of a funding mechanism is not how much capital it deploys — but how many builders it enables."**
> — AGI Future Foundation Funding Philosophy

The AGI Future Foundation implements **quadratic funding**, **retroactive public goods rewards**, and **milestone-based grant disbursement** to create the most capital-efficient public goods economy in open-source AGI development.

---

## 🌐 Funding Ecosystem Architecture

```mermaid
graph TD
    FUND["🌱 Public Goods\nFunding Engine"] --> QF["Quadratic Funding\nRounds"]
    FUND --> RETRO["Retroactive\nPublic Goods"]
    FUND --> DIRECT["Direct Grants\n(Milestone-Based)"]
    FUND --> MATCH["Matching Pool\nAmplification"]

    QF --> ROUND["Quarterly\nFunding Rounds"]
    QF --> COMM["Community\nMatching"]

    RETRO --> IMPACT["Impact\nAttestation"]
    RETRO --> IPC["Impact Credit\nRewards"]

    DIRECT --> GOV["DAO Governance\nApproval"]
    DIRECT --> MILE["Milestone\nVerification"]

    MATCH --> CORP["AGI Corp\nRevenue (10%)"]
    MATCH --> PART["Partner\nContributions"]
    MATCH --> GITCOIN["Gitcoin /\nGiveth Pools"]
```

---

## ⚖️ Quadratic Funding Model

### How Quadratic Funding Works

Quadratic Funding democratizes capital allocation by weighting **breadth of community support** over **depth of whale donations**.

**Formula:**
```
Matching Amount = (\u03a3\u221adonation_i)\u00b2 × IPC_weight_multiplier
```

### Comparison: Linear vs. Quadratic

| Scenario | Linear Funding | Quadratic Funding |
|----------|---------------|-------------------|
| 1 donor × $10,000 | $10,000 | $10,000 |
| 100 donors × $100 | $10,000 | **$100,000** matched |
| 1,000 donors × $10 | $10,000 | **$1,000,000** matched |
| **Winner** | Big donors | **Community favorites** |

### QF Round Structure

```mermaid
sequenceDiagram
    participant FOUND as Foundation
    participant BUILD as Builder
    participant COMM as Community
    participant DAO as DAO Treasury

    FOUND->>DAO: Seed Matching Pool (quarterly)
    BUILD->>DAO: Submit Project Proposal
    DAO->>COMM: Open Public Donation Period (21 days)
    COMM->>BUILD: Individual Donations (any amount)
    DAO->>DAO: Calculate Quadratic Matches
    DAO->>BUILD: Distribute Matching + Donations
    BUILD->>FOUND: Impact Report + IPC Earned
```

---

## 📅 Quarterly Funding Round Calendar

| Round | Window | Matching Pool | Focus Area |
|-------|--------|--------------|------------|
| **Q1** | Jan 1 - Mar 31 | $250,000 | Core Protocol & Safety |
| **Q2** | Apr 1 - Jun 30 | $250,000 | Tooling & Developer Experience |
| **Q3** | Jul 1 - Sep 30 | $500,000 | Community & Education |
| **Q4** | Oct 1 - Dec 31 | $500,000 | Research & Innovation |
| **Annual** | Rolling | $250,000 | Retroactive PGF |

**Total Annual Grants Budget: $1,750,000**

---

## 🏆 Retroactive Public Goods Funding (RetroPGF)

### Philosophy
Not all public goods can be predicted in advance. RetroPGF rewards **work that has already created value** — recognizing and compensating past contributions that benefited the ecosystem.

### RetroPGF Process

```mermaid
graph LR
    WORK["Completed\nWork"] --> NOM["Community\nNomination"]
    NOM --> ATTEST["Impact\nAttestation"]
    ATTEST --> BADGE["Badgeholder\nReview Panel"]
    BADGE --> VOTE["OP-style\nVoting Rounds"]
    VOTE --> REWARD["Token Reward\nDistribution"]
    REWARD --> IPC2["+ IPC Credits\nAwarded"]
```

### Badgeholder Criteria

| Requirement | Threshold |
|------------|----------|
| Minimum IPC | 1,000 |
| Contributor NFT | Architect or above |
| Active voting history | >70% participation |
| KYC verified | Required |
| Conflict of interest disclosure | Mandatory |

### RetroPGF Impact Categories

| Category | Weight | Examples |
|----------|--------|----------|
| Protocol Infrastructure | 30% | Core MCP, governance contracts |
| Developer Tooling | 25% | SDKs, testing frameworks |
| Education & Docs | 20% | Tutorials, wikis, videos |
| Community Building | 15% | Events, translations, onboarding |
| Safety & Audit | 10% | Security reviews, formal verification |

---

## 📊 Grant Program Tiers

```mermaid
graph TD
    GRANTS["📊 Grant Tiers"] --> MICRO["Micro Grants\n$100 - $1,000"]
    GRANTS --> SMALL["Small Grants\n$1,000 - $10,000"]
    GRANTS --> MED["Medium Grants\n$10,000 - $50,000"]
    GRANTS --> LARGE["Large Grants\n$50,000 - $250,000"]
    GRANTS --> FLAGSHIP["Flagship Projects\n$250,000+"]

    MICRO --> FAST["Fast-track\n48hr approval"]
    SMALL --> COMM2["Community vote\n7 day period"]
    MED --> FULL["Full DAO proposal\n21 day vote"]
    LARGE --> COUNCIL["Council review\n+ DAO vote"]
    FLAGSHIP --> BOARD["Board + Council\n+ DAO supermajority"]
```

### Grant Application Requirements by Tier

| Tier | KYC | Milestones | Reporting | Multi-sig |
|------|-----|-----------|-----------|----------|
| Micro | Basic | 1 | Completion | No |
| Small | Full | 2-3 | Monthly | Optional |
| Medium | Full + org | 3-5 | Bi-weekly | Required |
| Large | Enhanced | 5-8 | Weekly | Required |
| Flagship | Institutional | 8+ | Real-time | 3-of-5 |

---

## 🔗 OpenClaw Integration

The AGI Governance Copilot integrates with **OpenClaw** (gcc-foundation/gcc-openclaw-grants) to provide automated grant lifecycle management:

```mermaid
sequenceDiagram
    participant APP as Applicant
    participant COPILOT as AGI Governance Copilot
    participant OPENCLAW as OpenClaw
    participant CHAIN as On-Chain DAO

    APP->>COPILOT: Submit grant application
    COPILOT->>COPILOT: AI policy compliance check
    COPILOT->>OPENCLAW: Route to grant registry
    OPENCLAW->>CHAIN: Create on-chain grant record
    CHAIN->>CHAIN: DAO voting period
    CHAIN->>OPENCLAW: Approval signal
    OPENCLAW->>COPILOT: Milestone tracking enabled
    COPILOT->>APP: Disbursement schedule confirmed
    APP->>COPILOT: Milestone completion attestation
    COPILOT->>CHAIN: Release next tranche
```

### OpenClaw Features Used
- **Automated eligibility screening** (OFAC, sanctions)
- **On-chain milestone verification** via oracle attestation
- **Multi-sig disbursement** (3-of-5 guardian keys)
- **Impact reporting** with IPC auto-issuance
- **Dispute resolution** via arbitration protocol

---

## 💰 Matching Pool Sources

| Source | Annual Contribution | Notes |
|--------|-------------------|-------|
| AGI Corp Revenue Share | $700,000 (10% ARR) | Primary source |
| Foundation Treasury | $350,000 | DAO-governed |
| Partner Protocols | $250,000 | MOU-based |
| Token Buyback Yield | $150,000 | CorpCoin proceeds |
| Community Donations | $100,000+ | Tax-deductible |
| Gitcoin Partnerships | $100,000+ | Cross-matching |
| **Total Target** | **$1,650,000+** | **Growing YoY** |

---

## 📊 Impact Measurement Framework

### Key Performance Indicators

| KPI | Measurement | Target (Year 1) |
|-----|------------|------------------|
| Total grants disbursed | USD value | $1.5M |
| Projects funded | Count | 100+ |
| Builder retention rate | % returning | >60% |
| Milestone completion rate | % on-time | >85% |
| IPC credits issued | Total | 500,000+ |
| Community donors | Unique wallets | 5,000+ |
| Matching efficiency | Match ratio | 3:1+ |

### Grant Impact Lifecycle

```mermaid
graph LR
    APP2["Application"] --> SCREEN["Screening"]
    SCREEN --> VOTE2["DAO Vote"]
    VOTE2 --> FUND2["Funding"]
    FUND2 --> BUILD2["Build"]
    BUILD2 --> ATTEST2["Attestation"]
    ATTEST2 --> IMPACT2["Impact"]
    IMPACT2 --> IPC3["IPC Issued"]
    IPC3 --> RETRO2["Retro Eligible"]

    style APP2 fill:#4a90d9,color:#fff
    style FUND2 fill:#2d5a27,color:#fff
    style IMPACT2 fill:#d4a017,color:#000
    style IPC3 fill:#7b68ee,color:#fff
```

---

## 🌍 Ecosystem Partners

| Partner | Role | Integration |
|---------|------|-------------|
| **Gitcoin** | QF infrastructure | API + matching pool |
| **Giveth** | Donation processing | Cross-listing |
| **Optimism** | RetroPGF model | Methodology |
| **Octant** | Epoch-based grants | Co-funding |
| **Clr.fund** | On-chain QF | MACI privacy |
| **Hypercerts** | Impact attestation | IPC bridge |

---

*See also: [Token Economics](Token-Economics) | [Governance Model](Governance-Model) | [Integration (OpenClaw)](Integration)*

*Back to [Wiki Home](Home)*