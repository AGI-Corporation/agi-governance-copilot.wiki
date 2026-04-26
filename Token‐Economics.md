# Token Economics: W3T, CorpCoin & Impact Credits 💰⚡

> **"Tokens are not securities — they are governance rights, contribution receipts, and impact coordinates in a public goods economy."**
> — AGI Future Foundation Token Design Principles

The AGI Future Foundation's token ecosystem is purpose-built for **sustainable public goods funding**, **meritocratic governance**, and **transparent impact attribution** across the open-source AGI development community.

---

## 🌐 Token Ecosystem Overview

```mermaid
graph TD
    ECO["🌐 AGI Token Ecosystem"] --> W3T["🔵 W3T\nGovernance Token"]
    ECO --> CORP["🟢 CorpCoin\nRevenue Share"]
    ECO --> IPC["🟡 Impact Credits\nPublic Goods Weight"]
    ECO --> CNFT["🟣 Contributor NFTs\nReputation Layer"]

    W3T --> VOTE["Protocol Voting"]
    W3T --> STAKE["Staking Rewards"]
    W3T --> GRANT["Grant Allocation"]

    CORP --> DIV["Revenue Distribution"]
    CORP --> BUY["Buyback & Burn"]

    IPC --> QF["Quadratic Funding\nMultiplier"]
    IPC --> MATCH["Grant Matching\nWeight"]

    CNFT --> ACCESS["Protocol Access\nTiers"]
    CNFT --> REP["On-chain\nReputation"]
```

---

## 🔵 W3T: Governance Token

### Core Parameters

| Parameter | Value |
|-----------|-------|
| **Total Supply** | 1,000,000,000 W3T |
| **Initial Circulating** | 150,000,000 (15%) |
| **Token Standard** | ERC-20 (Ethereum) + SPL (Solana) |
| **Governance Mechanism** | 1 token = 1 vote (with delegation) |
| **Quorum Threshold** | 10% of circulating supply |
| **Proposal Threshold** | 100,000 W3T to submit |
| **Voting Period** | 7 days standard / 48hr emergency |
| **Timelock** | 48 hours post-vote |

### Vesting Schedule

```mermaid
gantt
    title W3T Token Release Schedule
    dateFormat YYYY-MM
    section Community
    Community TGE (10%)           :done, 2024-01, 2024-02
    Community Ecosystem (30%)     :active, 2024-02, 2026-02
    section Team
    Team Cliff                    :crit, 2024-01, 2025-01
    Team Vest (15%)              :2025-01, 2028-01
    section Investors
    Investor Lockup              :crit, 2024-01, 2024-07
    Investor Vest                :2024-07, 2026-07
    section Grants
    Grants Program (10%)         :active, 2024-01, 2027-01
```

### Allocation Breakdown

```mermaid
pie title W3T Token Allocation (1B total)
    "Community & Ecosystem" : 40
    "Foundation Treasury" : 20
    "Core Team (4yr vest)" : 15
    "Early Contributors" : 10
    "Public Goods Grants" : 10
    "Advisors (2yr vest)" : 5
```

### Utility Functions

| Function | Mechanism | Minimum W3T |
|----------|-----------|-------------|
| Protocol governance vote | 1T1V | 1 |
| Submit governance proposal | Threshold | 100,000 |
| Grant committee eligibility | Stake | 50,000 |
| Priority API access | Stake | 10,000 |
| Revenue sharing (CorpCoin earn) | Stake | 5,000 |
| Dispute resolution panel | Stake | 250,000 |

---

## 🟢 CorpCoin: Revenue-Share Token

### Core Parameters

| Parameter | Value |
|-----------|-------|
| **Total Supply** | 100,000,000 CORP |
| **Standard** | ERC-20 |
| **Backing** | 10% of AGI Corp quarterly ARR |
| **Distribution** | Pro-rata to staked W3T holders |
| **Buyback Mechanism** | Quarterly from protocol revenue |
| **Burn Rate** | 50% of buybacks burned |

### Revenue Flow Model

```mermaid
graph LR
    REV["AGI Corp\nAnnual Revenue"] --> SPLIT["Revenue Split"]
    SPLIT --> OPS["Operations\n(70%)"] 
    SPLIT --> TREAS["Foundation Treasury\n(20%)"]
    SPLIT --> CORP["CorpCoin Pool\n(10%)"]

    CORP --> BUY["Buyback from\nOpen Market"]
    BUY --> BURN["50% Burned\n(Deflationary)"]
    BUY --> DIST["50% Distributed\nto Stakers"]

    TREAS --> GRANTS["Quadratic Grants"]
    TREAS --> MATCH["Matching Pool"]
```

### CorpCoin Earning Tiers

| Tier | W3T Staked | CorpCoin APY | Voting Multiplier |
|------|-----------|-------------|------------------|
| **Bronze** | 1,000 - 9,999 | 2% | 1x |
| **Silver** | 10,000 - 49,999 | 5% | 1.5x |
| **Gold** | 50,000 - 249,999 | 9% | 2x |
| **Platinum** | 250,000+ | 15% | 3x |
| **Foundation** | Reserved | Protocol | Council seat |

---

## 🟡 Impact Credits (IPC): Public Goods Currency

### Design Philosophy
Impact Credits are **non-transferable, soulbound tokens** that measure and weight real-world contributions to the public goods ecosystem. They cannot be bought — only earned.

### Earning Mechanisms

| Activity | IPC Earned | Validation |
|----------|-----------|------------|
| Merged open-source PR | 10-100 IPC | Automated + peer review |
| Published governance proposal | 50 IPC | On-chain submission |
| Successful grant completion | 100-1000 IPC | Milestone attestation |
| Peer review / audit | 25 IPC | Reviewer consensus |
| Community education content | 10-50 IPC | Engagement metrics |
| Bug report (critical) | 200 IPC | Core team validation |
| Governance participation | 5 IPC/vote | Wallet attestation |

### Quadratic Funding Multiplier

```mermaid
graph LR
    DONORS["Individual Donors\n(many small = more power)"] --> QF["Quadratic\nFunding Formula"]
    IPC["Impact Credit\nWeight"] --> QF
    QF --> MATCH["Matching Pool\nAllocation"]
    MATCH --> PROJ["Public Goods\nProjects"]

    QF -. "sqrt(contribution) formula" .-> FORMULA["\u03a3(\u221adonation)\u00b2 \u00d7 IPC_weight"]
```

---

## 🟣 Contributor NFTs: Reputation Layer

### NFT Classes

| Class | Name | Requirement | Privileges |
|-------|------|-------------|------------|
| 🥉 | **Builder** | 100+ IPC + 1 merged PR | Basic API, governance weight 1.1x |
| 🥈 | **Architect** | 500+ IPC + 5 projects | Priority support, weight 1.25x |
| 🥇 | **Pioneer** | 2000+ IPC + major contribution | Council eligibility, weight 1.5x |
| 💎 | **Legend** | Foundation nomination | Permanent council seat, weight 2x |

### NFT Metadata On-Chain
```json
{
  "class": "Architect",
  "impact_credits": 847,
  "contributions": 23,
  "domains": ["governance", "safety", "MCP"],
  "joined": "2024-01-15",
  "reputation_score": 94.2,
  "voting_weight_multiplier": 1.25
}
```

---

## 📊 Token Economics Dashboard

### Key Metrics to Track

| Metric | Formula | Target |
|--------|---------|--------|
| **Circulating Supply %** | Circ / Total | <40% Year 1 |
| **Staking Ratio** | Staked / Circ | >60% |
| **Grant Velocity** | IPC issued / month | >10,000 |
| **CorpCoin APY** | Revenue / Staked | 5-15% |
| **Governance Participation** | Votes / Eligible | >25% |
| **Burn Rate** | CORP burned / quarter | >500K |

### Protocol Health Indicators

```mermaid
graph TD
    HEALTH["📊 Protocol Health"] --> SUPPLY["Supply Metrics"]
    HEALTH --> GOV["Governance Metrics"]
    HEALTH --> IMPACT["Impact Metrics"]

    SUPPLY --> S1["Staking ratio > 60%"]
    SUPPLY --> S2["Burn rate maintained"]
    SUPPLY --> S3["Circ supply controlled"]

    GOV --> G1["Quorum achieved > 10%"]
    GOV --> G2["Proposal quality score"]
    GOV --> G3["Timelock adherence"]

    IMPACT --> I1["IPC issuance rate"]
    IMPACT --> I2["Grant completion rate > 85%"]
    IMPACT --> I3["Builder retention"]
```

---

## 🛡️ Regulatory & Compliance Design

### Howey Test Analysis

| Test Element | W3T Status | Design Mitigation |
|-------------|-----------|-------------------|
| Investment of money | Partially | Earned via contribution |
| Common enterprise | Yes | Disclosed |
| Expectation of profit | Minimized | Utility-first framing |
| Efforts of others | Distributed | Fully decentralized governance |

### Token Classification Strategy
- **W3T**: Governance token → utility classification target
- **CorpCoin**: Revenue share → security token compliance (Reg D)
- **IPC**: Soulbound non-transferable → not a security
- **cNFT**: Reputation asset → utility classification

---

*See also: [Share Structure](Share-Structure) | [Governance Model](Governance-Model) | [Public Goods Funding](Public-Goods-Funding)*

*Back to [Wiki Home](Home)*