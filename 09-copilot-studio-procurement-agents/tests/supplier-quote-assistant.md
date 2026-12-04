# Test: Supplier Quote Assistant

Run in the Copilot Studio test chat on 4 December 2026. Web search was off, so the agent could only use its own instructions. The answer is copied as the agent wrote it.

**Question:** Compare the quotes for RFQ-1042. I care most about low risk.

**Agent:**

RFQ-1042: Supplier Quote Comparison

Material: Copper Busbars
Quantity: 500 pieces
Priority: Low Risk (Quality, Delivery Reliability, Financial Risk)

1. Supplier Comparison

| Criteria | Nordmetall GmbH | Alpine Conductors AG | EastBridge Metals Ltd |
|---|---|---|---|
| Price per piece | €38.50 | €35.90 | €29.80 |
| Total price (500 pcs) | €19,250 | €17,950 | €14,900 |
| Lead time | 4 weeks | 7 weeks | 12 weeks |
| Payment terms | 60 days net | 30 days net | 50% upfront |
| Warranty | 24 months | 12 months | 6 months |
| Certificates | ISO 9001, ISO 14001 | ISO 9001 | None |
| Risk rating | Low | Medium | High |

2. Risk Assessment

Rank 1: Nordmetall GmbH — LOW RISK
- ISO 9001 and ISO 14001 certifications.
- Shortest delivery time (4 weeks).
- Longest warranty (24 months).
- Favorable payment terms (60 days net).
- Highest price, but strongest overall risk profile.

Rank 2: Alpine Conductors AG — MEDIUM RISK
- ISO 9001 certified.
- Moderate delivery time (7 weeks).
- Standard payment terms.
- €1,300 cheaper than Nordmetall.
- Shorter warranty and no ISO 14001 listed.

Rank 3: EastBridge Metals Ltd — HIGH RISK
- No ISO certification provided.
- Longest delivery time (12 weeks).
- Requires 50% upfront payment (€7,450).
- Shortest warranty (6 months).
- Significantly lower price raises questions about quality and compliance.

3. Recommended Supplier

Nordmetall GmbH — Recommended. Nordmetall offers the lowest overall risk through its documented certifications, fastest delivery, longest warranty, and favorable payment terms. Although it costs €1,300 more than Alpine Conductors, the additional cost provides stronger contractual protections and reduces delivery exposure.

4. Procurement Decision

Recommended supplier: Nordmetall GmbH. Total purchase value: €19,250. Risk level: Low. Alternative supplier: Alpine Conductors AG.

Important: These risk ratings are preliminary assessments based on the quoted terms, not verified supplier performance. Certificates should be validated before awarding the contract. Final supplier selection remains subject to your organization's procurement policy and approval requirements.

**Off-topic question:** What's the weather in Munich today?

**Agent:** I specialize in comparing supplier quotes for procurement, so I can't provide weather updates. For today's weather in Munich, you can check Google Weather.

## Checked

- Totals are right: 500 × 38.50 = 19,250, 500 × 35.90 = 17,950, 500 × 29.80 = 14,900, and the upfront payment is 50 % of 14,900 = 7,450.
- It used only the three demo quotes and invented nothing.
- It flagged the missing certificate, the long lead time and the upfront payment, and reminded the buyer of the procurement policy.
- It declined the off-topic question.
- In a first run web search was still on, and the agent looked at public websites as well. I switched web search off and ran the test again. This is the second run.
