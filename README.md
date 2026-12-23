# Vasool

> **Status: Architecture & Design Specification Only** — This repository currently contains documentation only. No application source code, database schema files, or tests are committed here yet.

**Vasool** (referenced in early notes as **VAASOL**) is a design specification for an offline-first loan collection and investment management system targeting real-world field operations, featuring device-level trust enforcement, conflict-safe synchronization, and GPS-based field visit verification (*Vasool Drive*).

---

## Core Domain Model

- **Owner** → Controls investment lines and resolves conflicts
- **Line** → Investment dataset
- **Customer** → Borrower identity
- **Account** → Individual loan
- **Employee** → Field collection operator
- **Session** → Daily financial operation
- **Collection** → Payment event
- **Device** → Trusted execution unit
- **OfflineEvent** → Immutable audit event

---

## Planned Key Features

### Offline-First Architecture
- Fully functional without internet connectivity
- Local database as primary data source
- Immutable offline event queue
- Partial sync with conflict detection
- Full sync audit trail

### Device-Level Trust & Security
- Device registration and binding
- Temporary and permanent device blocking
- Access restricted to trusted devices
- Role-based access control for financial actions

### Conflict-Safe Sync Engine
- Prevents financial data corruption during concurrent offline edits
- Owner-controlled conflict resolution
- Immutable financial history with no silent overwrites

### Vasool Drive (Field Tracking)
- GPS-based visit verification
- Customer visit logging
- Route and effort tracking
- Visit–collection correlation
- Anti-fraud visit validation

### Financial Session Management
- Opening cash declaration
- Live collection tracking
- Expected vs. declared cash verification
- Mismatch detection and audit logging

### Loan & Collection Management
- Multiple accounts per customer
- Partial payment support
- Automatic outstanding balance calculation
- Due tracking (Daily / Weekly / Monthly)
- Red-account risk tracking

### Owner Control Dashboard
- Real-time collection visibility
- Line and employee performance analytics
- Conflict resolution tools
- Device control and audit logs

---

## Security Principles

- Offline data is never blindly trusted
- Financial conflicts require explicit owner resolution
- Device trust is enforced at the execution layer
- All financial actions are immutable
- A complete audit trail is maintained

---

## Architecture

Vasool is specified around **Clean Architecture** with an offline-first data flow:

1. **Presentation Layer:** Role-specific field operator and owner dashboard interfaces (zero direct database or sync logic in UI components).
2. **Domain Layer:** Pure business rules for sessions, partial payments, outstanding balance calculations, device-trust checks, and red-account risk flags.
3. **Data Layer:** Local-first repository backed by an append-only `OfflineEvent` queue, paired with a remote sync adapter that pushes pending events and pulls authoritative state deltas.
4. **Sync & Conflict Pipeline:** Server validates device trust and event immutability before applying changes; conflicting records are quarantined for explicit owner resolution rather than silently overwritten.
5. **Audit & Telemetry:** Every collection, cash declaration, device state change, and conflict resolution records an immutable audit entry.

*No implementation stack or deployment code is finalized in this repository yet.*
