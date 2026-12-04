# Event Lead Autopilot (Zapier + AI)

A Zapier automation that takes care of everything after someone signs up for an event (a made-up customer event of the car rental company). It cleans the data, checks GDPR consent, scores the lead with AI, sends a personal confirmation in German or English, adds a calendar invite, alerts sales about hot leads and sends a reminder the day before.

The situation: marketing teams copy sign-ups from a form into a spreadsheet by hand, send the same email to everyone, and sales hears about interesting companies days later.

![Zap diagram](docs/zap-diagram.png)

## The Zap (10 steps)

```
1  Google Forms      New Form Response
2  Formatter         Text → Titlecase (name)
3  Formatter         Text → Lowercase (email)
4  Filter            Only continue if consent = "Yes" and email contains "@"
5  AI by Zapier      Score lead + write personal first line (DE/EN)
6  Gmail             Send confirmation email (language from step 5)
7  Google Calendar   Add attendee to the event
8  Paths
   ├─ A "Hot lead"   (lead_score ≥ 4 OR type = Company)
   │     8A.1 Google Sheets  Create row in tab "Hot Leads"
   │     8A.2 Slack          Message to #sales-leads
   │     8A.3 Delay Until    1 day before event
   │     8A.4 Gmail          Reminder email
   └─ B "Everyone else"
         8B.1 Google Sheets  Create row in tab "Attendees"
         8B.2 Delay Until    1 day before event
         8B.3 Gmail          Reminder email
```

## Design decisions

- GDPR gate first. The consent filter runs before any AI call, sheet row or email. Without consent, nothing is stored or sent.
- The AI returns fields, not prose. The AI step outputs `lead_score` (1–5), `reason`, `first_line` and `greeting` as separate fields. Routing uses the numeric score, so a creative answer from the model can't send a lead down the wrong path.
- A rule backs up the AI. Every sign-up of type "Company" goes to sales, whatever score the AI gives, so an important lead never depends on the model alone.
- The scoring rubric is in the prompt. Each score has a written definition (5 = possible B2B customer, 1 = unclear), so results stay consistent and I can explain them to the sales team.
- The language follows the customer. The confirmation and greeting are written in the language chosen in the form.

## Test run (4 December 2026)

I built and ran the Zap on Zapier's Professional trial and sent the 6 sign-ups from `test_signups.csv` to it. The names and emails in that file are messy on purpose (`MARK JENKINS`, `Lena.Hoffmann@...`) to check the Formatter steps.

![Test run](tests/demo.gif)

| Sign-up | Expected | Score | Result |
|---|---|---|---|
| German student, clear goal | Path B | 2 | Everyone else ✓ |
| Company managing 300 company cars | Path A | 5 | Hot lead ✓ |
| German travel-agency professional | A or B | 5 | Hot lead ✓ |
| English student, "just curious" | Path B | 1 | Everyone else ✓ |
| Travel startup asking about partnership | Path A | 5 | Hot lead ✓ |
| No consent given | Stopped at filter | – | Filtered, nothing stored ✓ |

Zap history shows 5 successful runs and 1 filtered run. All 5 stored records have title-cased names and lowercase emails. The AI wrote the reason and first line in the sign-up's language (German for Lena and Aylin, English for the others).

What I changed for the test build, so the screenshots match:
- A webhook (Catch Hook) instead of Google Forms, so I could send the test sign-ups directly.
- A Zapier Table "Event Leads" instead of Google Sheets, with a `Path` column showing which branch each lead took.
- Gmail, Google Calendar, Slack and the Delay steps are not in the test build. Steps 1–6 and the path logic are the same as the design above.

Screenshots: `tests/zap-canvas.jpg`, `tests/zap-history.jpg`, `tests/table-names.jpg`, `tests/table-scores-paths.jpg`.

## Files

- `docs/zap-diagram.png`: the flow
- `docs/SETUP.md`: step-by-step build guide, including the full AI prompt
- `email_templates.md`: confirmation and reminder emails (DE/EN)
- `test_signups.csv`: test data with expected results
- `tests/`: screenshots and GIF from the test run

## Plan note
Zapier's free plan only runs two-step Zaps, so the multi-step flow needs the Professional trial (that's what I used for the test run). A two-step version that keeps running on the free plan would be *Google Forms → Google Sheets*.
