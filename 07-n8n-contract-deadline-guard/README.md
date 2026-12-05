# 07 · Contract Deadline Guard (n8n)

Rental, phone and gym contracts usually end with a notice period, and the last day to cancel is easy to miss. This workflow takes the text of a contract, finds the notice period and the end date, works out the last day to cancel, and sends back a calendar file (.ics) with a reminder 14 days before.

It runs without any account or API key. No LLM is involved: plain rules, so the result is the same every time and easy to test.

## What it does

`POST /webhook/contract-deadlines` with `{"text": "<contract text>"}` returns:

```json
{
  "notice_period": "3 Monate",
  "end_date": "2027-08-31",
  "auto_renewal": true,
  "cancel_by": "2027-05-31",
  "days_left": 188,
  "warnings": ["The contract renews automatically if you do not cancel in time."],
  "ics": "BEGIN:VCALENDAR..."
}
```

German and English texts both work (see `sample_contract_de.txt` and `sample_contract_en.txt`). Optional field `today` (YYYY-MM-DD) fixes the date, which is what the tests use.

## Run it

1. In n8n: Workflows → Import from file → `workflow.json`.
2. Activate it and call the production URL:

```bash
curl -X POST https://<your-n8n>/webhook/contract-deadlines \
  -H "Content-Type: application/json" \
  -d "{\"text\": \"Das Mietverhältnis ist befristet bis 31.08.2027. Kündigungsfrist: 3 Monate.\"}"
```

The logic itself runs without n8n: `node test.js`.

## Tested in n8n (5 Dec 2026)

Self-hosted n8n 2.46.6 (Docker), `workflow.json` imported unchanged, run through the test webhook. 4 runs, all succeeded, 90–254 ms each.

![Canvas after a successful run](docs/n8n-canvas-test-run.jpg)

| Input | Result |
|---|---|
| `sample_contract_de.txt` (WG room, ends 31.08.2027, 3 months notice) | cancel by **2027-05-31**, 177 days left, auto-renewal warning, .ics returned |
| `sample_contract_en.txt` (gym, ends 2027-03-31, 4 weeks notice) | cancel by **2027-03-03**, 88 days left, auto-renewal warning, .ics returned |
| Phone contract without end date or notice period | no guess: `cancel_by: null` and two warnings ("Check the contract by hand") |

All three match the dates worked out by hand. The calendar file has a reminder 14 days before the cancel date.

![Executions list](docs/n8n-executions.jpg)

## How it is built

- `extract.js` holds all the logic. `build_workflow.py` copies it into the n8n Code node, so the tested code and the workflow code are the same.
- Three nodes: Webhook, Code, Respond to Webhook.
- Month maths clamps to the last day of the month (3 months before 31.05. is 28.02., not 31.02.).
- If something is missing (no notice period, no end date) it says so in `warnings` instead of guessing.

## Limits

- It finds dates and periods with patterns, so unusual wording can be missed. Always read the contract.
- It does not know about legal rules for specific contract types or special rights to cancel.
- General information, not legal advice.
- Tested with the test webhook in a self-hosted n8n; not running 24/7 on a public server.

To rebuild after changing the logic: `python build_workflow.py`.
