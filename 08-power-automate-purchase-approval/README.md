# 08 · Purchase Request Approval (Power Automate)

A cloud flow for the boring part of buying things at work: someone asks for an item, the flow checks the total, and anything above 5,000 EUR goes to an approver before it moves on. Smaller requests don't need to wait for anyone.

It follows the same 5,000 EUR rule as the Purchase Request Helper agent in [project 09](../09-copilot-studio-procurement-agents). The two aren't connected yet: connecting the agent to the flow is the next step.

## How it works

1. Trigger. You start the flow by hand and fill in five fields: item, quantity, total price in EUR, needed-by date and reason.
2. Check. One condition compares the total price with the 5,000 EUR limit.
3. 5,000 EUR or more. The flow asks an approver and then emails the decision to the requester.
4. Under 5,000 EUR. The flow emails the requester that no approval is needed.

Connectors used: Approvals and Office 365 Outlook. Both sign in with a normal work or school account.

![The 4 December run: the total is under 5,000 EUR, so the approval steps are skipped and the no-approval email goes out](screenshots/demo.gif)

*The real run from 4 December 2026: 200 copper busbars for 3,200 EUR. Under 5,000 EUR, so the approval steps are skipped (grey) and the "no approval needed" email is sent (green).*

![The flow in the Power Automate designer](screenshots/flow-designer.jpg)

## Test run

Both branches have now run with made-up data.

**Under 5,000 EUR (4 December 2026).** 200 copper busbars (demo), 3,200 EUR total. The flow took the under-5,000 branch, sent the "no approval needed" email and finished as succeeded. A test run on 1 December also succeeded.

**5,000 EUR or more (5 December 2026).** 4 transformer cooling fan sets (demo), 7,800 EUR total. The flow sent an approval request with all five fields in the details, I approved it in the Power Automate approvals centre with a short comment, and the flow emailed the decision. The run took 1 min 59 s, almost all of it waiting for the approver.

![The approval run: request, approval and the finished run](screenshots/approval-demo.gif)

![Run view: True branch, Ask the approver and Email the decision both succeeded](screenshots/approval-run.jpg)

![Run history: both runs succeeded](screenshots/flow-run-history.jpg)

## Status

- The flow is saved and switched on in my university's Power Automate environment.
- It uses made-up data only. No real company or supplier data is involved.
- Both branches have been tested in real runs (see above). In the test, I was requester and approver at the same time; in real use the approver would be a manager.

## Why a flow and not just the agent

An agent that only answers questions can't change anything. Putting the approval rule in a flow keeps it in one visible place: the limit is a single value that a buyer or manager can read and change without touching the agent.
