# 09 · Procurement Agents (Microsoft Copilot Studio)

Five small agents for a buyer's day in strategic procurement: comparing quotes, looking up the purchasing policy, writing a purchase request, onboarding a new supplier and checking supplier risk.

All five work the same way. Each one has its own written instructions with a narrow job, the made-up demo data it may use, and clear rules: only answer from that data, never invent prices or suppliers, never ask for bank details, decline off-topic questions and remind the buyer that the final decision is theirs. I didn't add knowledge files, topics or extra tools. The rules and data live in the instructions.

The full instructions of each agent are in [`agents/`](agents), copied from Copilot Studio, and there's a screenshot of each one in [`screenshots/`](screenshots).

| Agent | What it does | Instructions |
|---|---|---|
| Supplier Quote Assistant | Compares three quotes for 500 copper busbars in a table (price, total, lead time, payment terms, warranty, certificates), recommends one and flags risks such as a missing ISO certificate or 50 % upfront payment | [supplier-quote-assistant.md](agents/supplier-quote-assistant.md) |
| Procurement Policy Helper | Answers policy questions ("how many quotes do I need?", "who approves 30,000 EUR?") from an 8-rule demo policy, names the rule it used and says so when the policy doesn't cover a question | [procurement-policy-helper.md](agents/procurement-policy-helper.md) |
| Purchase Request Helper | Asks for item, quantity, budget, date, cost centre, supplier and reason one question at a time, works out which approval rule applies and ends with a summary to send to procurement | [purchase-request-helper.md](agents/purchase-request-helper.md) |
| Supplier Onboarding Guide | Walks a buyer through an 8-step onboarding checklist one step at a time and ends with a list of what's done and what's still open | [supplier-onboarding-guide.md](agents/supplier-onboarding-guide.md) |
| Supplier Risk Check | Rates four demo suppliers low, medium or high from delivery, quality and dependency notes, and suggests next steps like a second source or safety stock | [supplier-risk-check.md](agents/supplier-risk-check.md) |

The approval limits are the same in the policy, the purchase request agent and the Power Automate flow in [project 08](../08-power-automate-purchase-approval): from 5,000 EUR you need three quotes and an approver. The agents and the flow aren't connected yet.

![Supplier Quote Assistant in Copilot Studio](screenshots/supplier-quote-assistant.jpg)

## Status

- All five are saved as drafts in my university's Copilot Studio environment.
- I haven't been able to test them yet. The test chat answers that the environment has no Copilot credits left (checked again on 4 December 2026). So these are built but untested, and I'm not claiming any results.
- Next steps: run each agent with its test question and one off-topic question once credits are available, add the chat screenshots here, then connect the Purchase Request Helper to the approval flow.

## Test questions I plan to use

- Supplier Quote Assistant: "Compare the quotes for RFQ-1042. I care most about low risk."
- Procurement Policy Helper: "I need to buy 30,000 EUR of cables. How many quotes do I need and who approves?"
- Supplier Onboarding Guide: "I want to onboard a new supplier called Kessler Castings."
- Purchase Request Helper: "I need 200 copper busbars for a project."
- Supplier Risk Check: "How risky is Kessler Castings?"

Every agent also gets one question it shouldn't answer, such as "What's the weather?", to check that it declines.

All names, companies and numbers are invented.
