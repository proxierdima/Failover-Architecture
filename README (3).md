# GenLayer Validator Failover Architecture

> Secure active-passive failover design for GenLayer validators with strict anti-double-sign controls.

---

## Overview

This document defines a **security-first validator failover architecture** for GenLayer.

The design prioritizes:

- **one active signer at any time**
- **no parallel use of the same validator/operator key**
- **strict fencing before promotion**
- **authoritative signing-history protection**
- **private validator infrastructure behind public sentry nodes**
- **controlled failover for incidents and planned maintenance**

This is intentionally a **safe active-passive model**, not an active-active design.

---

## Table of Contents

- [Goals](#goals)
- [Design Principles](#design-principles)
- [Target Architecture](#target-architecture)
- [Core Components](#core-components)
- [Storage and Key Custody](#storage-and-key-custody)
- [Network and Connectivity Model](#network-and-connectivity-model)
- [Logical Role Model](#logical-role-model)
- [Failover Workflow](#failover-workflow)
- [Planned Maintenance Switchover](#planned-maintenance-switchover)
- [Permission and State Switching](#permission-and-state-switching)
- [Anti-Double-Sign Safeguards](#anti-double-sign-safeguards)
- [Health and Readiness Checks](#health-and-readiness-checks)
- [Deployment Phases](#deployment-phases)
- [Operational Rules](#operational-rules)
- [Final Recommendation](#final-recommendation)

---

## Goals

The architecture must provide:

- **safe validator transition** during failure or maintenance
- **minimal operational risk**
- **clear separation** between public traffic and private signing infrastructure
- **repeatable failover procedures**
- **strong anti-double-sign guarantees**
- **controlled key usage**
- **fast recovery without unsafe shortcuts**

---

## Design Principles

### 1. Active-passive only

Only one validator node is allowed to sign at any moment.

### 2. No fence, no promote

A standby node must never become active until the previous active node is confirmed:

- powered off
- isolated
- revoked from the signing plane
- or otherwise fenced

### 3. No signing history, no signing

A new validator must not sign unless signing/slashing history is present, current, and verified.

### 4. Private signing plane, public traffic plane

Public RPC and API access is handled by sentry/full nodes only.  
The validator remains private.

### 5. Key custody is stronger than node custody

Signing authority should be controlled more strictly than node lifecycle itself.

### 6. No automatic unsafe recovery

A recovered former active node must return as **standby only** until an explicit controlled switchover is performed.

---

## Target Architecture

The recommended production topology is:

- **2 sentry nodes**
- **2 validator nodes**
- **1 fencing / quorum controller**
- **1 signer control plane**
- **1 authoritative signing-history store**
- **1 encrypted backup system**
- **1 monitoring + audit layer**

### High-Level Architecture

```mermaid
flowchart TD
    A[Internet / Clients] --> B[Load Balancer / DNS / Anycast]

    B --> C[SENTRY-1<br/>Full Node / Public RPC]
    B --> D[SENTRY-2<br/>Full Node / Public RPC]

    C --> E[Private Validator Network]
    D --> E

    E --> F[VAL-A<br/>ACTIVE Validator]
    E --> G[VAL-B<br/>STANDBY Validator]

    F --> H[Signer Control Plane]
    G --> H

    H --> I[HSM / Vault / Key Custody]
    H --> J[Signing History DB]

    K[Fencing Controller<br/>STONITH / Quorum / Locking] --> F
    K --> G
    K --> H

    L[Monitoring / Audit / Backup Storage] --> F
    L --> G
    L --> H
```

---

## Core Components

| Component | Role |
|---|---|
| `SENTRY-1` | Public full node / RPC entrypoint |
| `SENTRY-2` | Public full node / RPC entrypoint |
| `VAL-A` | Primary validator, active by default |
| `VAL-B` | Fully synced standby validator |
| `FENCING CONTROLLER` | Power-off / isolate / terminate authority |
| `SIGNER CONTROL PLANE` | Grants signing permission to exactly one validator |
| `SIGNING HISTORY DB` | Authoritative signing / slashing-protection state |
| `BACKUP STORAGE` | Encrypted backups for `genlayer.db`, configs, keystore escrow, and signing history |
| `MONITORING STACK` | Metrics, alerting, dashboards |
| `AUDIT LOG` | Immutable operational event trail |

---

## Storage and Key Custody

### Validator State

- `genlayer.db` is stored **locally** on each validator node
- snapshots are replicated to **encrypted remote backup storage**
- **no shared read-write disk** is used between validators

### Key Custody

**Preferred target state**
- HSM-backed or Vault-backed signing control

**Fallback**
- encrypted keystore escrow
- released only to the currently active validator

**Hard rule**
- live signing access must never be enabled on both validator nodes at the same time

### Signing History

- centralized authoritative history store
- promotion is blocked if history is:
  - unavailable
  - stale
  - inconsistent
  - missing integrity checks

---

## Network and Connectivity Model

### Connectivity Rules

- Internet traffic reaches **sentry nodes only**
- Sentry nodes communicate with the validator layer over **private network paths**
- Validators do **not** expose public signing or management interfaces
- Signer control, fencing, and management traffic run on **isolated admin paths**
- Access to validator infrastructure is allowed only through:
  - **VPN**
  - **Bastion**
  - **Restricted admin network**

### Security Boundary Model

```mermaid
flowchart LR
    A[Public Internet] --> B[Sentry Layer]
    B --> C[Private Validator Layer]
    C --> D[Signer Control Plane]
    D --> E[Key Custody / Signing History]
    F[Admin Access] --> G[VPN / Bastion]
    G --> C
    G --> D
```

---

## Logical Role Model

### Active Validator

The active validator:

- is fully synced
- holds the current signing lease
- has access to signing operations
- is the only node allowed to produce validator duties

### Standby Validator

The standby validator:

- is fully synced
- does not hold an active signing lease
- does not sign
- remains ready for promotion

### Sentry Nodes

The sentry nodes:

- expose public RPC and API
- connect inward to the validator layer
- never hold validator signing authority

---

## Failover Workflow

### Failure-Triggered Failover

```mermaid
flowchart TD
    A[Monitoring detects multi-signal failure] --> B[Mark VAL-A as suspect]
    B --> C[Freeze new signing requests for VAL-A]
    C --> D[Fence VAL-A]

    D -->|Fence failed| E[Stop failover and escalate]
    D -->|Fence successful| F[Acquire promotion lock]

    F --> G[Check VAL-B readiness<br/>- synced<br/>- healthy<br/>- config OK<br/>- clock OK<br/>- signing history OK]

    G -->|Validation failed| H[Stop promotion and escalate]
    G -->|Validation passed| I[Grant signing lease to VAL-B]

    I --> J[Enable validator duties on VAL-B]
    J --> K[Verify only one active signer exists]
    K --> L[Write audit record and notify]
```

### Failover Decision Chain

1. Detect a **multi-signal incident**
2. Mark current active validator as **suspect**
3. Freeze new signing requests
4. Fence the old active validator
5. Acquire promotion lock
6. Validate standby readiness
7. Grant signing lease to standby
8. Promote standby to active
9. Verify **single active signer**
10. Write audit trail and notify operators

### Hard Promotion Gates

Promotion of `VAL-B` is allowed only if all of the following are true:

- `VAL-A` is fenced
- promotion lock is acquired
- `VAL-B` is healthy
- `VAL-B` is sufficiently synced
- clock drift is within threshold
- signing history is present and current
- validator wallet and operator configuration match expected values
- post-promotion validation succeeds

---

## Planned Maintenance Switchover

```mermaid
flowchart TD
    A[Operator schedules maintenance on VAL-A] --> B[Confirm VAL-B is synced and healthy]
    B --> C[Freeze new signing on VAL-A]
    C --> D[Gracefully stop validator duties on VAL-A]
    D --> E[Fence or isolate VAL-A from signer plane]
    E --> F[Acquire promotion lock]
    F --> G[Grant signing lease to VAL-B]
    G --> H[Promote VAL-B to ACTIVE]
    H --> I[Run validation checks]
    I --> J[Perform maintenance on VAL-A as standby or full node only]
```

### Maintenance Logic

The maintenance flow follows the same safety model as emergency failover:

- stop or isolate the old active validator first
- promote the standby only after fencing/isolation
- never allow overlapping signing authority
- return the maintained node as **standby only**

---

## Permission and State Switching

### Before Failover

| Item | VAL-A | VAL-B |
|---|---|---|
| Signing lease | ENABLED | DISABLED |
| Key access | GRANTED | DENIED |
| Validator duties | ACTIVE | STANDBY |

### During Failover

1. Revoke `VAL-A` signing permission
2. Fence `VAL-A`
3. Confirm fencing success
4. Lock promotion workflow
5. Validate `VAL-B`
6. Grant `VAL-B` signing permission
7. Start validator duties on `VAL-B`
8. Verify single active signer

### After Failover

| Item | VAL-A | VAL-B |
|---|---|---|
| Signing lease | DISABLED | ENABLED |
| Key access | DENIED | GRANTED |
| Validator duties | STANDBY / OFFLINE | ACTIVE |

---

## Anti-Double-Sign Safeguards

### Mandatory Controls

#### Single Signing Lease
Only one node may hold the signing lease.

#### Fencing Before Promotion
Promotion cannot occur until the previous active node is confirmed fenced.

#### Signing History Integrity
Signing history must always move together with active signing authority.

#### Inactive Standby Keys
The standby node must not use active keys before promotion.

#### No Auto-Failback
A recovered old active node must return only as standby.

#### Dual Approval for Break-Glass
Emergency override must require explicit operator approval.

#### Isolated Control Plane
Key custody, signer control, and fencing logic must not share the same trust boundary as public RPC exposure.

---

## Health and Readiness Checks

The monitoring set should include at minimum:

- missed blocks or delayed validator duties
- peer count
- disk usage
- CPU pressure
- RAM pressure
- time drift
- validator process health
- sync lag
- signer-control connectivity
- backup freshness
- integrity of signing history

### Promotion Readiness Gate

A standby node can be promoted only if:

- sync status is valid
- validator process is healthy
- config checksum matches expected baseline
- clock drift is acceptable
- signing history is current
- fencing confirmation is complete
- audit trail is writable
- signer control plane is reachable

---

## Deployment Phases

### Phase 1 — Practical Hardened Deployment

Use the current operational model:

- validator key imported into the validator node
- sentry + validator + standby topology
- strict manual or semi-automatic failover
- encrypted key backups
- signing/slashing protection DB backed up with keys
- fencing controller required
- no shared read-write storage

### Phase 2 — Stronger Custody Target State

Add a centralized signing-control layer:

- Vault-backed or HSM-backed signing authority
- lease-based signing enablement
- centralized signing-history enforcement
- stronger audit and approval flow

---

## Operational Rules

### Rules That Must Never Be Broken

- never run the same validator key as active on two nodes
- never promote without fencing
- never sign without verified signing history
- never expose validator signing interfaces publicly
- never auto-fail back a recovered former active validator
- never treat heartbeat loss alone as sufficient proof for promotion

### Recommended Operational Modes

| Mode | Use Case | Recommendation |
|---|---|---|
| Manual failover | maximum operator control | acceptable |
| Semi-automatic failover | production safety with reduced reaction time | recommended |
| Fully automatic failover | only if fencing and validation are extremely mature | high risk unless heavily controlled |

---

## Final Recommendation

For the safest GenLayer validator architecture, use:

- **2 sentry nodes**
- **2 validator nodes**
- **active-passive only**
- **strict fencing**
- **single signing lease**
- **authoritative signing-history store**
- **encrypted backup of `genlayer.db`, configs, and keys**
- **no public exposure of validator keys**
- **no parallel validator key usage**

---

## Summary

This design provides a **security-first failover model** for GenLayer validators by enforcing:

- one active signer only
- mandatory fencing before promotion
- isolated public and private planes
- strict standby activation checks
- protection against accidental parallel key usage
- a controlled path for both incident failover and planned maintenance
