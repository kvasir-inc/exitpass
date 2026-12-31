# ExitPass — Technical Assessment

**IT Architect Feasibility Score: 6.5/10**

## Why Harder Than LexHerit

Three hard problems stacked simultaneously:
1. **Two-sided marketplace liquidity** — the binding risk; engineering can't de-risk it
2. **Regulated payment/escrow flows** — mitigated via licensed EMI partner (e.g., MANGOPAY)
3. **AMLD5/6 exposure** — KYC/AML compliance across jurisdictions

MVP realistically **12-15 months** with revenue only at deal closing.

## Architecture Highlights

### Deal Workflow Engine
- **Temporal** for long-running, stateful deal workflows (LOI → DD → financing → closing)
- Deals span weeks/months — need durable execution, not request-response

### Escrow via Partner EMI
- Platform **never becomes a money transmitter**
- Partner-EMI architecture (PSD2 licensed institution holds funds)
- Legal opinion mandatory pre-Phase 3

### AI Valuation (Explainable)
- **XGBoost + SHAP** + human valuer sign-off
- Range-estimator, not black-box point estimate
- EU private-SME transaction data is scarce — comparables engine critical
- Closed-deal data flywheel improves model over time

### Shared Engine with LexHerit
Per tech assessment §2.3, ExitPass reuses:
- Multi-tenant EU SaaS skeleton
- Versioned jurisdiction-pack document engine
- Multilingual legal content ops
- Notary routing infrastructure
- Audit ledger patterns

## Recommended Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (multilingual, 24 EU languages) |
| Backend | NestJS / Go |
| Workflow | Temporal |
| Database | PostgreSQL + JSONB |
| Valuation | Python (XGBoost, SHAP) |
| Document engine | Shared with LexHerit |
| Escrow | Partner EMI API (MANGOPAY-type) |
| Hosting | EU regions only (GDPR) |

## Integration Requirements

| Integration | Purpose |
|---|---|
| EMI/Payment partner | Escrow, payment processing |
| National registries | Company verification, extract retrieval |
| Notary networks | Deed execution, closing coordination |
| Lenders (KfW, Bpifrance) | Financing marketplace |
| eID/EUDI wallet | Identity verification |
| Accounting software | Financial data import for valuation |

## Security & Compliance

- **GDPR:** EU hosting, data minimization, DPO required
- **AMLD5/6:** KYC/AML on all transaction parties
- **PSD2:** Via partner EMI (never own licence)
- **DAC6:** Cross-border arrangement reporting awareness
- **Audit trail:** Immutable logging for all deal actions

## Development Timeline

| Phase | Duration | Deliverable |
|---|---|---|
| Phase 1 | 3-4 months | Readiness SaaS + valuation module + buyer waitlist (1 corridor) |
| Phase 2 | 6-12 months | Verified listings + facilitated deals via partners |
| Phase 3 | 12-24 months | Financing marketplace + API licensing |

> "Full stack from day one" would realistically take 18-24 months and is the wrong sequence.

## Technical Risks

| Risk | Mitigation |
|---|---|
| Marketplace liquidity (non-tech) | Partnership-sourced supply; SaaS wedge first |
| Valuation accuracy (scarce data) | Human-in-the-loop; range estimates; comps flywheel |
| Multi-jurisdiction complexity | Corridor-by-corridor expansion; versioned jurisdiction packs |
| Escrow regulation | Partner EMI from day 1; legal opinion pre-P3 |