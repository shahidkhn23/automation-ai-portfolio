# 09 · Procurement Agents (Microsoft Copilot Studio)

Five small agents for a buyer's day in strategic procurement: comparing quotes, looking up the purchasing policy, writing a purchase request, onboarding a new supplier and checking supplier risk.

All five work the same way. Each one has its own written instructions with a narrow job, the made-up demo data it may use, and clear rules: only answer from that data, never invent prices or suppliers, never ask for bank details, decline off-topic questions and remind the buyer that the final decision is theirs. I didn't add knowledge files, topics or extra tools. The rules and data live in the instructions.

![Live test: the Procurement Policy Helper answers a policy question and declines an off-topic one](tests/demo.gif)

*A real test in the Copilot Studio test chat: it names the right rule for 30,000 EUR and declines a question about the weather.*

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

## Tests

I tested all five on 4 December 2026 in the Copilot Studio test chat, each with its main question and one off-topic question. Web search was off, so they could only use their own instructions. The full answers and what I checked are in [`tests/`](tests):

| Agent | Test question | Result |
|---|---|---|
| Supplier Quote Assistant | "Compare the quotes for RFQ-1042. I care most about low risk." | Correct totals, recommends Nordmetall, flags EastBridge (no ISO certificate, 50 % upfront, 12 weeks) |
| Procurement Policy Helper | "I need to buy 30,000 EUR of cables. How many quotes do I need and who approves?" | Rule 2: three quotes, team lead approves |
| Purchase Request Helper | "I need 200 copper busbars for a project." (full conversation) | Works out 6,000 EUR, applies the right rule and asks for a reason when only one supplier is named |
| Supplier Onboarding Guide | "I want to onboard a new supplier called Kessler Castings." (full conversation) | Goes step by step, refuses to save a pasted bank account number, ends with done/open lists |
| Supplier Risk Check | "How risky is Kessler Castings?" | High risk because of single source and full capacity, suggests a recovery plan and a second supplier |

All five declined the off-topic question ("What's the weather in Munich today?").

![Purchase Request Helper test](tests/purchase-request-helper-test.jpg)

What I learned while testing:

- New agents have web search switched on by default. In the first quote test the agent also looked at public websites, even though the answer came from the demo quotes. I switched web search off for all five and ran every test again.
- The agents use the signed-in user's profile. The purchase request summary included my name and email, which the instructions don't ask for. For a real rollout I'd tell it not to add personal data to the summary.

How they're set up: the first versions I built in my university's environment use the newer agent experience, and that environment has no Copilot credits, so their test chat doesn't answer. I created my own trial environment and rebuilt the same five agents there as standard agents, with the same instructions, and that's where the tests ran. The screenshots in [`screenshots/`](screenshots) show the instructions in the university environment.

Next steps: connect the Purchase Request Helper to the approval flow in project 08, and give the agents their data as knowledge files instead of putting it in the instructions.

All names, companies and numbers are invented.
