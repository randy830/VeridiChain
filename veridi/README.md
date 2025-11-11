# VeridiChain

> Decentralized Sustainability Tracking & Verification Protocol

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Clarity](https://img.shields.io/badge/Clarity-Smart%20Contract-5546ff)](https://clarity-lang.org/)

## Overview

VeridiChain is a blockchain-based protocol that enables transparent, immutable tracking of ecological impact metrics. By combining decentralized verification mechanisms with tokenized incentives, VeridiChain creates a trustless ecosystem for validating and rewarding sustainable practices.

## Core Features

###  Impact Tracking
- Submit quantifiable sustainability metrics on-chain
- Immutable record-keeping across configurable epochs
- Threshold-based validation ensures data quality

###  Decentralized Verification
- Community-driven verification system
- Authorized verifiers validate impact submissions
- Reputation-based credibility scoring

###  Tokenized Rewards
- Earn VERDIX tokens for verified contributions
- Dynamic reward calculation based on impact magnitude
- Transferable fungible token standard

###  Transparent Governance
- Participant registry with reputation tracking
- Real-time protocol statistics
- Administrative controls for epoch management

## Architecture

```
┌─────────────────────────────────────────┐
│         VeridiChain Protocol            │
├─────────────────────────────────────────┤
│                                         │
│  Participants → Submit Impact Metrics   │
│        ↓                                │
│  Verifiers → Validate Submissions       │
│        ↓                                │
│  Protocol → Mint VERDIX Rewards         │
│        ↓                                │
│  Ledger → Immutable Impact Record       │
│                                         │
└─────────────────────────────────────────┘
```

## Key Components

### Participant Registry
Tracks all registered participants with comprehensive metadata:
- Registration timestamp (block height)
- Total cumulative contributions
- Verification count and reputation score
- Active status management

### Impact Ledger
Multi-dimensional mapping structure storing:
- Participant address + epoch as composite key
- Metric values with timestamps
- Verification status and verifier attribution

### Verifier Credentials
Authorization system for trusted validators:
- Binary authorization flag
- Historical verification count
- Credibility rating (0-100 scale)

### VERDIX Token
Native fungible token implementing:
- Minting upon successful verification
- Standard transfer functionality
- Balance inquiry interface

## Getting Started

### Prerequisites
- Stacks blockchain node
- Clarity CLI tools
- Wallet with STX for transaction fees

### Deployment

```bash
# Deploy contract
clarinet contract deploy veridichain

# Initialize as participant
clarinet contract call veridichain initialize-participant

# Submit impact metric
clarinet contract call veridichain submit-impact-metric u5000
```

### Verification Workflow

1. **Participant Registration**
   ```clarity
   (contract-call? .veridichain initialize-participant)
   ```

2. **Submit Impact Metric**
   ```clarity
   (contract-call? .veridichain submit-impact-metric u10000)
   ```

3. **Verifier Validation**
   ```clarity
   (contract-call? .veridichain verify-impact-submission 'SP... u1)
   ```

4. **Receive VERDIX Rewards**
   - Automatic minting upon verification
   - Reward = metric-value × 50

## Configuration

### Constants
- `minimum-impact-threshold`: 1000 units
- `reward-multiplier`: 50x
- `verification-period`: 144 blocks (~24 hours)

### Administrative Functions
- `authorize-verifier`: Grant verification privileges
- `advance-epoch`: Progress to next measurement period
- `toggle-protocol-status`: Emergency circuit breaker

## Read-Only Queries

```clarity
;; Check participant information
(contract-call? .veridichain get-participant-info 'SP...)

;; View impact record
(contract-call? .veridichain get-impact-record 'SP... u1)

;; Get protocol statistics
(contract-call? .veridichain get-protocol-statistics)

;; Check VERDIX balance
(contract-call? .veridichain get-verdix-balance 'SP...)
```

## Security Considerations

- **Authorization Checks**: All sensitive functions validate caller permissions
- **Data Validation**: Metric thresholds prevent spam submissions
- **Immutable Records**: Impact ledger entries cannot be modified post-verification
- **Circuit Breaker**: Protocol can be paused via administrative controls

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | err-unauthorized | Caller lacks required permissions |
| u101 | err-invalid-metric | Metric below minimum threshold |
| u102 | err-insufficient-balance | Inadequate token balance |
| u103 | err-already-registered | Duplicate registration attempt |
| u104 | err-not-found | Requested record does not exist |
| u105 | err-threshold-not-met | Minimum requirements not satisfied |

## Use Cases

- **Carbon Credit Tracking**: Verify and tokenize emission reductions
- **Renewable Energy Certificates**: Validate clean energy production
- **Waste Management**: Track recycling and circular economy metrics
- **Water Conservation**: Monitor and reward water usage efficiency
- **Biodiversity Protection**: Quantify habitat restoration efforts

## Roadmap

- [ ] Multi-signature verification requirements
- [ ] Slashing mechanisms for fraudulent submissions
- [ ] Cross-chain bridge for VERDIX token
- [ ] Oracle integration for automated data feeds
- [ ] Governance token for protocol parameters