# Customer Review Intelligence (n8n + LLM)

An n8n automation for a made-up car rental company. It takes raw customer reviews in German and English and turns them into structured data, urgent alerts and a weekly briefing for the product team.

The situation it's built for: reviews come in from Google, Trustpilot and the app stores in two languages. Someone reads them by hand, the urgent ones (safety problems, legal threats) get missed, and the product managers never see the patterns.

![Workflow diagram](docs/workflow-diagram.png)

A real test run in n8n (self-hosted, free-tier chat API). Green means the node ran.

![n8n test run](docs/n8n-canvas-test-run.jpg)

## What it does

Flow 1: triage in real time (webhook)
1. A review is POSTed to the webhook
2. Code node cleans and validates the input
3. An LLM (tested with an open-weight 120B model through a free-tier chat API; `workflow.json` uses a small hosted chat model) returns the language, sentiment, category, urgency, an English summary and a reply draft in the customer's language
4. The AI output is checked against a list of allowed values. If the AI call fails or returns junk, a rule-based fallback takes over and the review is flagged for a human, so nothing gets lost
5. The caller gets a JSON response immediately
6. Every review is logged to Google Sheets
7. Urgent reviews (safety, legal threat, 1–2 stars + negative, or AI failure) go to Slack `#customer-alerts` with the suggested reply

Flow 2: weekly briefing (schedule)

Every Monday at 08:00 it reads the last 7 days from the sheet and counts reviews by sentiment, category and branch. The AI then writes a 150-word briefing (trend, the top 2 problems with numbers, one suggestion) and it goes to the product team as an HTML email.

## Design decisions
- Structured output with validation, instead of trusting free text from the model
- Three retries and continue-on-error on the API call, with a fallback path
- A human stays in the loop: the AI drafts replies and a person sends them
- A cheap model is enough for classification, so it costs a fraction of a cent per review

## Set the model first
Both workflow files use placeholders so they work with any chat-completions API. In the "Call LLM" style HTTP nodes, replace `https://YOUR-LLM-HOST/v1/chat/completions` with your provider's URL, and in "Normalize & Validate" and "Build Weekly Stats" replace `YOUR-MODEL` with a model name from that provider.

## Run it for free
Two things normally cost money here: n8n Cloud and the model API key. Both have free alternatives:
- **n8n:** the self-hosted Community edition is free. Install Docker Desktop, then run
  `docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n` and open http://localhost:5678.
- **AI model:** import `workflow-free.json` instead of `workflow.json`. It calls a chat API that has a free tier and doesn't ask for a credit card. Create a key there and put it in a *Header Auth* credential: name `Authorization`, value `Bearer <your key>`.
- The model is set in the "Normalize & Validate" and "Build Weekly Stats" nodes. Pick one from your provider's model list and change it there. If you get an error about `response_format`, delete that line in "Normalize & Validate"; the parse step already handles messy output.
- Free tiers have rate limits. Fine for testing with the sample reviews, not for thousands of reviews.

## Google Sheets on self-hosted n8n
The one-click "Sign in with Google" only exists on n8n Cloud. Self-hosted needs your own Google OAuth app (free, about 20 min):
1. Google Cloud Console: create a project and enable the Google Sheets API and the Google Drive API
2. Google Auth Platform: give the app a name, choose External as the audience (it stays in testing mode) and add yourself as a test user
3. Clients, then Create, then Web application, with the redirect URI `http://localhost:5678/rest/oauth2-credential/callback`
4. Paste the Client ID and Client Secret into the n8n *Google Sheets OAuth2* credential and sign in with Google. You'll see "Google hasn't verified this app", which is normal for your own test app, so just continue
5. In both Sheets nodes, pick the tab From list instead of typing its name, so you don't get typos

## Setup (about 15 minutes)
1. n8n Cloud trial or self-hosted (`docker run -it --rm -p 5678:5678 n8nio/n8n`)
2. *Workflows → Import from File →* `workflow.json`
3. Credentials:
   - Model API: create a *Header Auth* credential, name `Authorization`, value `Bearer <your key>`, select it in both "AI" nodes
   - Google Sheets: OAuth; create a sheet with a tab named `Reviews` and paste its URL into both Sheets nodes. Add this header row:
     `review_id, received_at, source, branch, author, rating, text, language, sentiment, category, urgency, summary_en, reply_draft, ai_status, ai_error, needs_escalation`
   - Slack and Gmail: OAuth; set your channel and recipient
4. Click *Test workflow*, then send the samples:
   ```bash
   ./send_samples.sh https://YOUR-N8N/webhook-test/review-intake
   ```

`sample_reviews.json` contains 5 test reviews: a German pickup complaint, a positive English review, a German legal threat about a damage charge, an app bug, and a safety issue.

## Results (real runs, 8 and 11 Nov 2026)
Self-hosted n8n (Docker) + a free-tier chat API, open-weight 120B model, the 5 reviews from `sample_reviews.json`. First run (8 Nov) without Google Sheets; second run (11 Nov) with Google Sheets connected. Slack and the Gmail send step are not connected.

| Review | AI result | Escalated |
|---|---|---|
| DE, 1★, 50 min wait at counter | negative · pickup_wait · German reply draft | yes |
| EN, 5★, quick pickup, clean car | positive · English reply draft | no |
| DE, 2★, charged for old scratch, legal threat | negative · damage_claim · urgency high | yes |
| EN, 3★, app crashes adding a driver | neutral · booking_app | no |
| EN, 1★, brake warning light, hotline unreachable | negative · car_condition · urgency high | yes |

- Escalation: 5/5 as expected. Reply language matched the review: 5/5.
- Category: 4/5 ideal. The brake review was labelled `car_condition`; `safety` would have been better. It was still escalated because urgency was high.
- One reply draft contained a placeholder (`[phone/email]`). That's why drafts go to a human before anything is posted.
- Google Sheets (11 Nov): all 5 reviews were appended to the sheet; the weekly flow's *Read Reviews* step read the same 5 rows back.
- Weekly briefing (11 Nov): the flow ran up to the finished email (subject *"Review briefing 2026-11-11: 5 reviews, avg 2.40"*, the correct average of 1+5+2+3+1). The model wrote the summary, e.g. *"Customer satisfaction fell to 2.4 / 5, driven by long pickup waits and unaddressed safety alerts"*. One weak spot: it counted 2 "pickup wait" complaints, but one of those two reviews was positive. The stats step should only pass the negative reviews per category to the AI.
- On 11 Nov the brake review was labelled `safety` (on 8 Nov: `car_condition`). Same input, different label. LLM output isn't fully deterministic, which is why the validation step is there.
- First run failed with `401 Invalid API Key` (credential typo). The fallback kicked in as designed: the review was still answered, logged and flagged instead of being lost.

## Re-run on 5 Dec 2026
Same setup, same 5 reviews, run again to check the flow still works. All 5 executions succeeded (about 2.8–4.3 s each including the Sheets write; the AI response came back in 0.8–1.8 s).

![Successful run on 5 Dec](docs/n8n-run-2026-12-05.jpg)

| Review | AI result | Escalated |
|---|---|---|
| DE, 1★, 50 min wait | negative · pickup_wait · German reply | yes |
| EN, 5★, quick pickup | positive · English reply | no |
| DE, 2★, old scratch, legal threat | negative · damage_claim · urgency high | yes |
| EN, 3★, app crash | neutral · booking_app | no |
| EN, 1★, brake warning light | negative · car_condition · urgency high | yes |

- Escalation 5/5 and reply language 5/5 again.
- The brake review was labelled `car_condition` this time (11 Nov: `safety`). Earlier runs today also gave `safety`. Same input, different label, which is why escalation does not depend on one field.
- The German wait review got urgency `low` (11 Nov: `medium`). It was still escalated by the rule "negative and 1–2 stars".
- The Google Sheets login had expired since November (the Google app is in testing mode). The first runs failed at the Sheets step while the reviews were still answered. After reconnecting, all 5 rows were appended:

![Rows in the Reviews sheet](docs/google-sheet-2026-12-05.jpg)

## Next steps
- Pull reviews automatically from the Google Business Profile API instead of the webhook
- Approve-and-send replies from Slack buttons
- Dashboard in Looker Studio on top of the sheet
