# Neural Layer 2 Guardian

A decentralized security and governance protocol for protecting neural network models on Layer 2 blockchain networks. Ensure model integrity, prevent unauthorized modifications, and manage AI computational resources with transparent, immutable mechanisms.

## Overview

Neural Layer 2 Guardian creates a robust ecosystem for AI model protection:
- Secure model versioning and attribution
- Computational resource management
- Reputation-based access control
- Transparent model validation and auditing

The platform leverages blockchain technology to ensure:
- Immutable model versioning
- Verifiable computational contributions
- Transparent governance mechanisms
- Secure resource allocation

## Architecture

```mermaid
graph TD
    A[Model Registration] --> B[Active Model Lifecycle]
    B --> C[Contribution Phase]
    C --> D[Validation Phase]
    D --> E[Model Version Finalization]
    E --> F[Resource Distribution]
    
    B --> G[Reputation System]
    C --> G
    D --> G
    
    H[Network Actions] --> I[Model Endorsement]
    H --> J[Resource Allocation]
    H --> K[Governance Voting]
```

### Core Components
- Model Registration System
- Contribution Tracking
- Validation Mechanism
- Resource Distribution
- Reputation Management
- Governance Features

## Contract Documentation

### guardian.clar

The main contract managing the complete lifecycle of neural network model governance.

#### Key Features:
- Model registration and versioning
- Computational contribution tracking
- Validation and audit mechanisms
- Resource and reward distribution
- Reputation tracking
- Governance interactions

#### Access Control
- Model creators: Can register and manage models
- Contributors: Can submit computational work
- Validators: Can audit and validate contributions
- Platform admin: Can manage global parameters

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for interactions

### Basic Usage

1. Register a Model:
```clarity
(contract-call? .guardian register-model 
    "Neural Image Classifier" 
    "Advanced computer vision model" 
    "computer-vision" 
    u43200 
    u1000000)
```

2. Submit Computational Work:
```clarity
(contract-call? .guardian submit-work 
    u1 
    "Training Batch v1" 
    0x...)
```

3. Validate Contribution:
```clarity
(contract-call? .guardian validate-contribution u1)
```

## Function Reference

### Public Functions

#### Model Management
```clarity
(register-model (title (string-ascii 100)) (description (string-utf8 500)) (domain (string-ascii 50)) (validation-duration uint) (stake uint))
(finalize-model-version (model-id uint))
```

#### Contribution Operations
```clarity
(submit-work (model-id uint) (title (string-ascii 100)) (contribution-hash (buff 32)))
(validate-contribution (contribution-id uint))
(allocate-resources (model-id uint) (amount uint))
```

#### Reward Claims
```clarity
(claim-contribution-rewards (contribution-id uint))
(claim-model-creator-rewards (model-id uint))
```

#### Governance Features
```clarity
(endorse-model (model-id uint))
(revoke-model-endorsement (model-id uint))
```

## Development

### Testing
1. Clone the repository
2. Install dependencies: `clarinet install`
3. Run tests: `clarinet test`

### Local Development
1. Start Clarinet console: `clarinet console`
2. Deploy contract: `(contract-call? .guardian ...)` 

## Security Considerations

### Limitations
- Maximum 100 contributions per model
- Maximum 100 endorsements per model
- Model validation duration limits: 12 hours minimum, 6 months maximum

### Best Practices
- Always verify model status before interactions
- Check contribution eligibility before claiming
- Avoid self-validation
- Verify transaction success
- Consider computational resource costs

### Platform Fees
- Model registration: 1 STX
- Default contribution fee: 0.1 STX
- Platform fee: 5% of rewards
- Reward distribution:
  - Top contributor: 50%
  - Second contributor: 30%
  - Third contributor: 15%
  - Model creator: 5%