# OracleRep

A Stacks smart contract for data feed reputation management, featuring accuracy tracking, uptime monitoring, and cryptographic proof verification for oracle providers.

---

## Description

OracleRep provides a decentralized reputation system for oracle data providers on the Stacks blockchain. It allows consumers and administrators to track the historical accuracy of submitted data feeds, monitor provider uptime, and verify the integrity of submitted data through cryptographic proofs. Reputation scores are computed on-chain, giving data consumers a trustless mechanism to evaluate and select reliable oracle sources.

---

## Features

- **Accuracy Tracking**: Records and scores each oracle submission against verified outcomes to build a historical accuracy profile per provider.
- **Uptime Monitoring**: Tracks submission cadence and penalizes providers for missed reporting windows, maintaining an uptime percentage per oracle.
- **Cryptographic Proof Verification**: Validates submitted proofs alongside data feeds to ensure data authenticity and tamper-resistance before updating reputation state.
- **Reputation Scoring**: Aggregates accuracy and uptime metrics into a composite reputation score queryable by any consumer.
- **Provider Registration**: Allows oracle providers to register and associate a public key for proof verification.
- **Slashing Mechanism**: Penalizes providers who submit fraudulent or unverifiable data, reducing their reputation score accordingly.
- **Admin Controls**: Supports governance functions for setting scoring parameters and managing the verified outcome registry.

---

## Contract Functions

### Public Functions

| Function | Parameters | Purpose |
|---|---|---|
| `register-provider` | `(pubkey (buff 33))` | Registers a new oracle provider with their public key. Must be called before any data submission. |
| `submit-feed` | `(feed-id uint) (value int) (proof (buff 65)) (timestamp uint)` | Submits a data feed entry along with a cryptographic proof. The proof is verified before the submission is recorded. |
| `report-uptime` | `(provider principal) (window-id uint)` | Marks a provider as active for a given reporting window. Called by the provider or a designated reporter. |
| `finalize-round` | `(feed-id uint) (verified-value int)` | Admin-only. Records the verified outcome for a feed round and triggers accuracy scoring for all participants. |
| `slash-provider` | `(provider principal) (feed-id uint) (reason (string-ascii 256))` | Admin-only. Penalizes a provider for a verified infraction, reducing their reputation score and recording the reason. |
| `update-scoring-params` | `(accuracy-weight uint) (uptime-weight uint)` | Admin-only. Updates the weighting of accuracy versus uptime in composite score calculation. |
| `deregister-provider` | none | Allows a provider to voluntarily deregister and remove themselves from active monitoring. |

### Read-Only Functions

| Function | Parameters | Purpose |
|---|---|---|
| `get-reputation-score` | `(provider principal)` | Returns the composite reputation score for a given provider. |
| `get-accuracy-record` | `(provider principal)` | Returns total submissions, correct submissions, and derived accuracy percentage. |
| `get-uptime-record` | `(provider principal)` | Returns total expected windows, active windows, and derived uptime percentage. |
| `get-provider-info` | `(provider principal)` | Returns provider registration details including public key and registration block. |
| `get-feed-round` | `(feed-id uint)` | Returns the latest round data for a feed, including verified value and finalization status. |
| `get-slash-history` | `(provider principal)` | Returns a list of slash events recorded against a provider. |
| `is-provider-registered` | `(provider principal)` | Returns a boolean indicating whether a provider is currently registered and active. |
| `get-scoring-params` | none | Returns the current accuracy and uptime weight configuration. |

### Private Functions

| Function | Parameters | Purpose |
|---|---|---|
| `verify-proof` | `(pubkey (buff 33)) (value int) (proof (buff 65))` | Validates a cryptographic proof against the provider's registered public key and submitted value. |
| `calculate-accuracy-score` | `(provider principal)` | Computes the accuracy component of the reputation score from historical submission records. |
| `calculate-uptime-score` | `(provider principal)` | Computes the uptime component of the reputation score from window activity records. |
| `compute-composite-score` | `(accuracy-score uint) (uptime-score uint)` | Combines accuracy and uptime scores using the configured weighting parameters. |
| `record-submission-outcome` | `(provider principal) (feed-id uint) (correct bool)` | Updates accuracy records for a provider after a round is finalized. |
| `assert-admin` | none | Checks that the transaction sender is the contract administrator and throws an error if not. |

---

## Installation

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- [Clarinet](https://github.com/hirosystems/clarinet) v2 or later

### Install Clarinet

**macOS (Homebrew):**