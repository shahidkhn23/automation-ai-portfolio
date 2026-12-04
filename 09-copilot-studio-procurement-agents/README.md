# 09 · Procurement Agents (Microsoft Copilot Studio)

Five small agents for a buyer's day in strategic procurement. Each one shows a different part of Copilot Studio, and each one is quick to explain.

All five use made-up sample data. Web search is switched off on every agent, so they can only answer from their instructions and knowledge, and each one declines off-topic questions and reminds the buyer that the final decision is theirs.

| Agent | What it does | Copilot Studio feature |
|---|---|---|
| Supplier Quote Assistant | Compares supplier quotes on price, delivery time and payment terms, recommends one and flags risks | Knowledge sources and comparison instructions |
| Procurement Policy Helper | Answers questions like "how many quotes do I need?" or "who approves 30,000 EUR?" from a sample policy, and says it doesn't know when the policy is silent | Knowledge with strict answer-only-from-source rules |
| Supplier Onboarding Guide | Walks a buyer through onboarding a new supplier, one document and check at a time | Topic with question nodes and branching |
| Purchase Request Helper | Collects item, quantity, budget and need-by date and passes the request on | Questions plus a Power Automate flow as a tool ([project 08](../08-power-automate-purchase-approval)) |
| Supplier Risk Check | Summarises risks per supplier from fact sheets and audit notes, such as late deliveries or a single source | Several knowledge files and summarising instructions |

## Status, honestly

- All five are built and saved as drafts in my university's Copilot Studio environment.
- I could not run them in the test chat. That environment had no Copilot Studio credits left, so Copilot Studio refused to answer. They are built, but not yet tested.
- Next step: run each one with its test question plus one off-topic question, and add screenshots here.

## Test questions I plan to use

- Supplier Quote Assistant: "Compare the quotes for RFQ-1042. I care most about low risk."
- Procurement Policy Helper: "I need to buy 30,000 EUR of cables. How many quotes do I need and who approves?"
- Supplier Onboarding Guide: "I want to onboard a new supplier called Kessler Castings."
- Purchase Request Helper: "I need 200 copper busbars for a project."
- Supplier Risk Check: "How risky is Kessler Castings?"

Every agent also gets one question it shouldn't answer, such as "What's the weather?", to check that it declines.

The names and companies in the examples are invented.
