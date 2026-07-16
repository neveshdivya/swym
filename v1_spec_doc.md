# V1 Specification Doc: Merchant Churn Risk Analytics Framework

This document outlines the risk scoring framework, data schemas, and deterministic recommendation engines powering the **RiskShield** platform.

---

## 1. Merchant Data Schema Shape

Each merchant profile is modeled dynamically. The schema supports the tracking of transactional, behavioral, and operational metrics:

```typescript
interface MerchantRecord {
  id: string;                  // Unique identifier (UUID/Serial)
  name: string;                // Legal trading name of the merchant
  tier: 'Enterprise' | 'Mid-Market' | 'SMB'; // Portfolio client tier
  monthlyVolume: number;       // Current monthly processed volume in USD ($)
  momChange: number;           // Month-over-Month volume change percentage
  chargebackRate: number;      // Chargeback transaction rate percentage
  refundRate: number;          // Customer refund rate percentage
  openTickets: number;         // Count of current open customer/technical tickets
  daysSinceLogin: number;      // Days since last portal authentication
  actionExecuted: boolean;     // Indicator if churn mitigation task was initiated
  ticketId: string | null;     // Auto-generated ticket ID for tracking operations
}
```

---

## 2. Risk Calculation Scoring & Thresholds

The **Portfolio Churn Score** is a weighted, additive score capped at **100 points max**. Signals are categorized and evaluated based on critical operational thresholds:

### Additive Weighting Matrix

| Risk Indicator | Condition / Threshold | Added Points | Rationale |
| :--- | :--- | :--- | :--- |
| **MoM Volume Change** | $\le -30\%$ | **+40** | High indicator of client churn, routing changes, or technical failure. |
| | $\le -10\%$ and $> -30\%$ | **+20** | Warning indicator of declining platform dependency. |
| **Chargeback Rate** | $\ge 1.5\%$ | **+30** | Card Brand fine threshold violation. High regulatory risk. |
| | $\ge 1.0\%$ and $< 1.5\%$ | **+15** | Elevated risk. Network monitoring pre-compliance flags. |
| **Refund Rate** | $\ge 5.0\%$ | **+15** | Severe checkout issues, fraudulent activity, or defective fulfillment. |
| | $\ge 3.0\%$ and $< 5.0\%$ | **+8** | Moderate operational friction. |
| **Open Support Tickets** | $\ge 8$ tickets | **+15** | Support backlog causing client frustration. |
| | $\ge 4$ and $< 8$ tickets | **+8** | Rising account friction. |
| **Days Since Last Login** | $\ge 30$ days | **+20** | Total inactivity indicator. Account has likely gone cold. |
| | $\ge 14$ and $< 30$ days | **+10** | Warning indicator of declining admin portal usage. |

### Risk Level Categorization

The final aggregate risk score is mapped to three operational action tiers:
*   **Critical Risk (Red Banner):** Score $\ge 60$ (Immediate human outreach required)
*   **Medium Risk (Amber Banner):** Score $30 \le \text{Score} < 60$ (Targeted automated and scheduled reviews)
*   **Low Risk (Emerald Banner):** Score $< 30$ (Routine health monitoring)

---

## 3. Deterministic Decision Matrix

When a merchant enters an elevated risk state (Medium/Critical), the system selects the **Primary Risk Trigger** and the corresponding **Actionable Next Step** using a priority-ordered logic cascade:

* **Trigger 1: Card Brand Threshold Breach (Chargeback Rate >= 1.5%)**
  * *Next Step:* Launch Chargeback Mitigation Plan
  * *Operational Action:* Deploy alert triggers and enable automated 3D Secure rules.

* **Trigger 2: Critical Volume Collapse (MoM Change <= -30%)**
  * *Next Step:* Schedule Executive QBR & Support Call
  * *Operational Action:* Dispatch account manager for commercial reviews.

* **Trigger 3: Support Backlog (Open Tickets >= 8)**
  * *Next Step:* Escalate to Senior Account Manager
  * *Operational Action:* Expedite queue support logs.

* **Trigger 4: Critical Inactivity (Days Inactive >= 30)**
  * *Next Step:* Trigger Re-engagement Sequence
  * *Operational Action:* Automated email outreach.

* **Trigger 5: High Refund Rate (Refund Rate >= 5.0%)**
  * *Next Step:* Initiate Product Integration Audit
  * *Operational Action:* Code assessment on integration gateways.
