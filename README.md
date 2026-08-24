# Supplier Evidence Access Records Handoff Control Platform

## The Problem

Supplier evidence custody changes can create gaps in accountability when handoff recipients, purposes, approvals, and custody confirmation are not governed in a single record.

## The Solution

This service governs records handoff through review, authority approval, custody confirmation, and assurance closure with role checks, ordered transitions, audit events, and atomic persistence.

## Live Demo and Tech Stack

The service runs on `http://localhost:65509/health` with Node.js, Express, atomic JSON persistence, Vitest, and GitHub Actions.

## Local Setup and Run Instructions

```bash
npm install
npm test
npm start
```

## System Documentation

### System Architecture Diagram
```mermaid
flowchart LR
  Requester --> API --> Domain --> Store
```

### Entity-Relationship Diagram
```mermaid
erDiagram
  HANDOFF_CASE ||--o{ AUDIT_EVENT : records
```

### Data Flow Diagram
```mermaid
flowchart LR
  Request --> Review --> Approve --> Confirm --> Close
```

### Use Case Diagram
```mermaid
flowchart LR
  Requester --> Request
  Custodian --> Confirm
```

### Sequence Diagram
```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  U->>A: Request records handoff
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
