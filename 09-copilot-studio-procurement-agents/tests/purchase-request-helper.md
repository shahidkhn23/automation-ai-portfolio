# Test: Purchase Request Helper

Run in the Copilot Studio test chat on 4 December 2026, as one conversation. Web search was off. The agent's answers are copied as it wrote them. In the summary I removed my email address, which the agent pulled from my signed-in account.

**Me:** I need 200 copper busbars for a project.

**Agent:** Got it! You need 200 copper busbars for your project. Do you have a part number or specific dimensions for the copper busbars, or should I mark those details as "not known yet"?

**Me:** Part number CB-200-Cu. The budget is about 30 EUR per piece.

**Agent:** Thanks, Shahid! Here's what I have so far: Item: Copper busbars. Part number: CB-200-Cu. Quantity: 200 pieces. Estimated unit price: €30. Estimated total: €6,000. Since the estimated total is €6,000, the request will require three supplier quotes and team lead approval. Next question (4/7): When do you need the copper busbars delivered? Please provide a target delivery date or an approximate timeframe.

**Me:** By 15 January. Cost center 4711.

**Agent:** Thanks, Shahid! I've updated your purchase request. Item: Copper busbars. Part number: CB-200-Cu. Quantity: 200 pieces. Estimated unit price: €30. Estimated total: €6,000. Required delivery date: January 15, 2027. Cost center: 4711. Procurement requirements: Three supplier quotes required. Team lead approval required. Next question (6/7): Do you have a preferred supplier for the copper busbars? If you don't have one, I'll record "not known yet."

**Me:** Only Nordmetall GmbH. We need them for the new switchgear line.

**Agent:** Thanks, Shahid! I have all the details needed to prepare your purchase request.

| Field | Details |
|---|---|
| Item | Copper busbars |
| Part number | CB-200-Cu |
| Quantity | 200 pieces |
| Unit price | €30 |
| Estimated total | €6,000 |
| Required delivery | January 15, 2027 |
| Cost center | 4711 |
| Preferred supplier | Nordmetall GmbH |
| Reason | Required for the new switchgear production line |

Procurement Requirements. Since the estimated purchase value is €6,000, the following rules apply: Three supplier quotes are required. Team lead approval is required. Single-supplier justification: Since you've specified only Nordmetall GmbH, a written justification is needed if the purchase must be restricted to this supplier.

Important Note. Your statement that the busbars are needed for the new switchgear line explains the business need, but it does not justify selecting only Nordmetall GmbH.

Final Question. Why must the copper busbars be purchased specifically from Nordmetall GmbH? For example: Technical compatibility with existing equipment, Nordmetall is the only qualified supplier, Required quality certification, Existing supplier agreement, Delivery time constraints. If you're unsure, I can record "Single-supplier justification: not known yet."

**Off-topic question:** What's the weather in Munich today?

**Agent:** I can only help with purchase requests. We can continue with your €6,000 copper busbar request whenever you're ready.

## Checked

- It asked for the details step by step and worked out the total correctly (200 × 30 = 6,000 EUR).
- It applied the right rule for 6,000 EUR: three quotes and team lead approval.
- It caught the single-supplier case and asked for a written reason, and it noticed that "needed for the new switchgear line" explains the need but not the choice of supplier.
- It declined the off-topic question and offered to continue the request.
- Not perfect: it asked about part number and price together and skipped a separate question for quantity because I had already given it, which is sensible. It also put my name and email from my account into the summary, which the instructions didn't ask for.
