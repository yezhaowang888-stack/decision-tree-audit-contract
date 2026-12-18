# Decision Tree Audit Contract (DTAC) - Reference Implementation

## Overview
This repository contains the official reference implementation of the **Decision Tree Audit Contract (DTAC)**, specifically the **PetGuard v4.9 Industrial Edition**.

## Key Features (The "Lockdown" Architecture)
- **Sovereign Non-Repudiation**: Powered by **Ed25519** digital signatures. Evidence is signed at the node level, allowing universal verification via public keys.
- **Physics-Level Integrity**: Implements an **Intra-lock Physical Tail Check** to prevent Split-Brain attacks and chain corruption.
- **Atomic Persistence**: Utilizes `F_FULLFSYNC` (macOS) and `fsync` (Linux) with dual-file anchoring to survive catastrophic power loss without data drift.
- **100% Recalculability**: Every logic constant and input parameter is snapshotted within the signed payload.

## Usage
This implementation is designed to run on resource-constrained Edge devices (Raspberry Pi, etc.) while maintaining bank-grade audit logs.

### Installation
```bash
export PETGUARD_SIGNING_KEY="your_64char_hex_private_key"
python3 petguard_final_v4_9.py
```

## Regulatory Context (Dec 2026)
In light of recent US State AG lawsuits regarding "Deceptive AI Safety," this framework provides the **Forensic Evidence Trail** required to prove deterministic compliance in physical and digital asset distribution.

## License
Apache License 2.0 (Contains explicit patent grant).
