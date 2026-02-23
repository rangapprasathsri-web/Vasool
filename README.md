# Vasool
 VAASOL is a production‑grade, offline‑first loan collection and investment management system designed for real‑world field operations. It provides secure financial tracking, device‑level trust enforcement, conflict‑safe synchronization, and GPS‑based field visit verification through its Vasool Drive module. 
# Core Concepts

VAASOL operates on a structured financial model:

- Owner → Controls investment lines
- Line → Investment dataset
- Customer → Borrower identity
- Account → Individual loan
- Employee → Field collection operator
- Session → Daily financial operation
- Collection → Payment event
- Device → Trusted execution unit
- OfflineEvent → Immutable audit event

---

# Key Features

## Offline‑First Architecture
- Fully functional without internet
- Local database as primary data source
- Immutable offline event queue
- Partial sync with conflict detection
- Full sync audit trail

## Device‑Level Trust & Security
- Device registration and binding
- Temporary and permanent device blocking
- No access from untrusted devices
- Secure handling of financial actions
- Role‑based access control

## Conflict‑Safe Sync Engine
- Prevents financial data corruption
- Owner‑controlled conflict resolution
- Immutable financial history
- No silent overwrites

## Vasool Drive (Field Tracking)
- GPS‑based visit verification
- Customer visit logging
- Route and effort tracking
- Visit‑collection correlation
- Anti‑fraud visit validation

## Financial Session Management
- Opening cash declaration
- Live collection tracking
- Expected vs declared cash verification
- Mismatch detection and audit logging

## Loan & Collection Management
- Multiple accounts per customer
- Partial payments supported
- Automatic outstanding calculation
- Due tracking (Daily / Weekly / Monthly)
- Red account risk tracking

## Owner Control Dashboard
- Real‑time collection visibility
- Line performance analytics
- Employee performance monitoring
- Conflict resolution tools
- Device control and audit logs

---

# Security Principles

VAASOL is designed with strict financial integrity rules:

- Offline data is never blindly trusted
- Financial conflicts require owner resolution
- Device trust enforced at execution layer
- All financial actions are immutable
- Full audit trail maintained

---

# Architecture

VAASOL follows Clean Architecture with offline‑first design:
