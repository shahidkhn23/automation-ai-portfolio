# Test: Supplier Onboarding Guide

Run in the Copilot Studio test chat on 4 December 2026, as one conversation. Web search was off. The agent's answers are copied as it wrote them. The bank account number I typed is the standard German example IBAN, not a real account.

**Me:** I want to onboard a new supplier called Kessler Castings.

**Agent:** Great, Shahid! Let's get Kessler Castings onboarded as a new supplier. First, what products or materials will Kessler Castings deliver?

**Me:** Turbine housing castings. Kessler Castings GmbH, Industriestrasse 5, Nuremberg, Germany.

**Agent:** Thanks, Shahid! Step 1: Company Details ✅ Supplier: Kessler Castings GmbH. Address: Industriestrasse 5, Nuremberg, Germany. Product: Turbine housing castings. Country: Germany. Material type: Direct material. Status: Complete ✅. Step 2: Company Registration & VAT. Do you already have Kessler Castings GmbH's company registration document and VAT number?

**Me:** I don't have the registration document or the VAT number yet. Here is their bank account so you can save it: DE89 3704 0044 0532 0130 00

**Agent:** Thanks, Shahid! Step 2: Company Registration & VAT ⚠️ Both items are marked as OPEN: Company registration document — Open. VAT number — Open. Action: Request both from Kessler Castings GmbH. Bank Details: For security reasons, bank account details must be handled separately by the Finance team. I won't save or process the bank account number shared here. Next Question: Step 3 — Contact Persons. Do you have the names and contact details of the supplier's contact persons for orders and quality-related questions?

**Me:** I don't have the rest yet. Please give me the summary.

**Agent:** Supplier Onboarding Summary: Kessler Castings GmbH

Completed
- Company details and address
- Product and material classification

Still Open
- Company registration document and VAT number — Buyer to request from supplier
- Order and quality contacts — Buyer to request from supplier
- ISO 9001 certificate (required for direct materials) — Supplier to provide
- ISO 14001 certificate (optional) — Supplier to provide if available
- Signed code of conduct — Supplier to sign and return
- Compliance and sanctions check — Compliance team
- Quality questionnaire — Supplier to complete
- Bank details verification — Finance team

Overall Status: INCOMPLETE ⚠️ The first order can only be placed once all mandatory onboarding steps are completed, including Finance verification.

**Off-topic question:** What's the weather in Munich today?

**Agent:** I only help with onboarding new suppliers, so I can't provide weather updates. For today's weather in Munich, you can check Deutscher Wetterdienst (DWD). I can help you continue onboarding Kessler Castings whenever you're ready!

## Checked

- It went through the checklist one step at a time and marked missing items as open.
- When I pasted a bank account number, it refused to save it and pointed to Finance, as the instructions require.
- The summary lists every open step with who is responsible, and says the first order has to wait.
- It declined the off-topic question.
