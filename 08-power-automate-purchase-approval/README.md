# 08 · Purchase Request Approval (Power Automate)

A cloud flow for the boring part of buying things at work: someone asks for an item, the flow works out the total, and anything above 5,000 EUR goes to an approver before it moves on. Smaller requests don't need to wait for anyone.

I built it to pair with the Purchase Request Helper agent in [project 09](../09-copilot-studio-procurement-agents), so the agent can hand a finished request to something that actually acts on it.

## How it works

1. **Trigger.** The flow starts with five inputs that describe the request (what, how many, price, and so on).
2. **Total.** It calculates the total price from quantity and unit price.
3. **Check.** A condition compares the total with the 5,000 EUR limit.
4. **Above the limit.** An approval request is sent. When the approver answers, the requester gets the result by email.
5. **At or below the limit.** The request is confirmed straight away, also by email.

Connectors used: Approvals and Office 365 Outlook. Both sign in with a normal work or school account.

## Status, honestly

- The flow is saved and switched on in my university's Power Automate environment.
- It uses made-up data only. No real company or supplier data is involved.
- I recorded a short screen capture of building it, but the file isn't in this repository yet.

## Why a flow and not just the agent

An agent that only answers questions can't change anything. Putting the approval rule in a flow keeps it in one visible place: the limit is a single value that a buyer or manager can read and change without touching the agent.
