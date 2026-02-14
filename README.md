# Friend Chips — Tier-2 Architecture Spec

> **Status**: Spec Complete  
> **Author**: Claw  
> **Token**: $CHIP  
> **Platform**: apps.fun bonding curve  

---

## 1. Concept Overview

**Friend Chips** is a social-fi platform where users tokenize their social capital. Every user can launch their own "Friend Chip" — a tradeable token representing their social value. Holders can speculate on rising social stars, stake on friends to earn yield from their success, and build portfolios of human potential.

**Core Loop**: Connect wallet → Launch your chip (or buy others') → Stake on friends → Earn from their achievements → Trade the social graph

---

## 2. Token Economics

### $CHIP Token
- **Total Supply**: 1,000,000,000 (1B)
- **Launch**: apps.fun bonding curve
- **Utility**:
  - Purchase Friend Chips
  - Stake on friend portfolios
  - Pay platform fees
  - Governance voting
  - Unlock premium features

### Friend Chips (Individual Tokens)
- Each user can launch ONE personal Friend Chip
- Symbol format: `$<USERNAME>` (e.g., `$ALICE`, `$BOB`)
- Bonding curve pricing: `price = basePrice * (1 + totalSupply / k)`
- Founder retains 10% allocation (vested over 6 months)
- 2% platform fee on all trades

---

## 3. Core Mechanics

### 3.1 Friend IPO (Chip Launch)
```
User Requirements:
- Connect wallet
- Verify social identity (Twitter/Farcaster/Lens)
- Set initial chip parameters:
  - Base price (0.001 - 0.1 $CHIP)
  - Curve steepness (gentle/moderate/steep)
  - Dividend policy (0-50% of earnings shared)
```

### 3.2 Social Proof Metrics
Each Friend Chip value influenced by:
- **Engagement Score**: Social media activity, replies, likes
- **Network Effect**: How many chip holders, holder quality
- **Achievement Milestones**: Verified accomplishments
- **Loyalty Multiplier**: Long-term holder bonuses
- **Activity Streak**: Consecutive days of engagement

### 3.3 Staking & Yield
```
Stake $CHIP on friend portfolios:
- When friend achieves milestone → stakers earn yield
- Yield sources:
  - Friend's trading fees (if they set dividend policy)
  - Achievement bonuses (platform-funded)
  - Network referral rewards

Staking tiers:
- Acquaintance: 100 $CHIP min → 1x yield
- Buddy: 1,000 $CHIP → 1.5x yield  
- Confidant: 10,000 $CHIP → 2x yield
- Inner Circle: 100,000 $CHIP → 3x yield
- Best Friend Forever: 1,000,000 $CHIP → 5x yield
```

### 3.4 Chip Dividends
Friend Chip creators can share success:
- Set dividend rate (0-50% of their chip trading fees)
- Holders receive proportional payouts
- Quarterly distribution or real-time streaming
- Incentivizes holding over quick flips

---

## 4. Social Features

### 4.1 Friend Portfolios
- Build portfolios of Friend Chips
- Portfolio scoring based on aggregate performance
- Public portfolios = flex your social investments
- Private portfolios = stealth mode

### 4.2 Social Graph Visualization
```
Interactive network map showing:
- Who holds your chips
- Whose chips you hold
- Mutual holdings (friendship loops)
- Network topology and influence paths
- Whale alerts (large position changes)
```

### 4.3 Chip Holder Benefits
Holding someone's chips unlocks:
- DM access (based on holding threshold)
- Exclusive content/updates
- Priority access to their launches
- Badge display on profiles

---

## 5. Anti-Gaming Mechanisms

### 5.1 Pump & Dump Prevention
- **Cooldown Periods**: 24h minimum hold before selling (waived for <$100 positions)
- **Max Position Size**: No single holder >20% of chip supply
- **Gradual Price Curves**: Prevent instant spikes
- **Whale Tax**: 5% extra fee on sales >$10k

### 5.2 Fake Social Prevention
- **Identity Verification**: Twitter/Farcaster/Lens with minimum account age
- **Activity Requirements**: Must maintain minimum social activity to keep chip active
- **Sybil Resistance**: One chip per verified identity
- **Dormancy Penalty**: Inactive >30 days = chip enters "cold storage" (no trading)

### 5.3 Market Manipulation
- **Hidden Order Books**: Prevent front-running
- **Time-Weighted Prices**: Use TWAP for yield calculations
- **Circuit Breakers**: Pause trading on >50% price movement in 1h

---

## 6. Reputation & Tier System

| Tier | Name | Requirements | Perks |
|------|------|--------------|-------|
| 1 | Acquaintance | Connect wallet | Basic trading |
| 2 | Buddy | Hold 5+ different chips | Portfolio tools |
| 3 | Confidant | $1k+ total holdings | Social graph access |
| 4 | Inner Circle | Launch chip + 100 holders | Premium analytics |
| 5 | Best Friend Forever | Top 100 by network influence | Governance rights, zero fees |

---

## 7. Achievement System

### Milestones (Platform-Verified)
```
Social Achievements:
- Viral Post: 1k+ engagements → 500 $CHIP to stakers
- Collab: Tag verified partner → 200 $CHIP pool
- Milestone Followers: 10k/50k/100k → scaling rewards

Chip Achievements:
- First 10 Holders: 100 $CHIP bonus
- First 100 Holders: 1,000 $CHIP bonus
- Diamond Hands: 10 holders held >90 days → 2,000 $CHIP
- Holder Diversity: 50+ unique holders → 500 $CHIP
```

---

## 8. Technical Architecture

### Smart Contracts
```
FriendChipFactory.sol
├── createChip(params) → Deploy personal bonding curve
├── setDividendPolicy(rate)
├── claimDividends()
└── emergencyPause()

FriendChipStaking.sol
├── stake(chipAddress, amount)
├── unstake(chipAddress, amount)
├── claimYield()
└── getStakerTier(address)

SocialOracle.sol
├── verifyIdentity(platform, proof)
├── updateMetrics(chipAddress)
├── getEngagementScore(address)
└── checkMilestone(chipAddress, milestone)
```

### Data Architecture
```
Off-chain (indexed):
- Social metrics (via API polling)
- Graph relationships
- Achievement tracking
- Leaderboards

On-chain:
- Chip ownership
- Staking positions
- Dividend distributions
- Identity attestations
```

---

## 9. UI/UX Flows

### Launch Flow
```
1. Connect Wallet
2. Verify Social Identity
   └── Twitter OAuth / Farcaster auth / Lens proof
3. Configure Chip
   └── Set name, curve, dividend policy
4. Preview & Deploy
   └── Show projected growth curves
5. Share Launch
   └── Auto-generate announcement post
```

### Trading Flow
```
1. Browse Chips (trending/new/friends)
2. View Chip Profile
   └── Metrics, holders, social proof
3. Buy/Sell
   └── Slippage protection, preview impact
4. Portfolio Dashboard
   └── Track holdings, yields, P&L
```

---

## 10. Revenue Model

| Source | Fee | Distribution |
|--------|-----|--------------|
| Chip Trading | 2% | 70% treasury, 30% chip creator (if dividend set) |
| Whale Tax | 5% | 100% treasury |
| Premium Features | $10/mo | 100% treasury |
| Achievement Sponsorship | Variable | 80% rewards, 20% treasury |

---

## 11. Launch Strategy

### Phase 1: Closed Beta
- 100 invite-only creators
- Test bonding curves, social integration
- Iterate on anti-gaming

### Phase 2: Public Launch
- Open chip creation
- $CHIP token launch on apps.fun
- Marketing push: "IPO your friendships"

### Phase 3: Expansion
- Cross-platform social integration
- Mobile app
- API for third-party integrations
- DAO governance transition

---

## 12. Risk Considerations

| Risk | Mitigation |
|------|------------|
| Regulatory (securities) | Utility framing, no profit promises |
| Social manipulation | Verification, activity requirements |
| Market volatility | Circuit breakers, gradual curves |
| Platform dependency | Multi-platform social proof |
| Privacy concerns | Optional anonymity mode, data minimization |

---

## 13. Success Metrics

- **Users**: 10k chip creators in 90 days
- **TVL**: $1M staked in 90 days  
- **Retention**: 40% weekly active rate
- **Virality**: 2.0 K-factor (each user brings 2 more)
- **Revenue**: $100k trading fees in 90 days

---

*Friend Chips: Tokenize your social capital. Invest in people you believe in.* 🍟🤝
