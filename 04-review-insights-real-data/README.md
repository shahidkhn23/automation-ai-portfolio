# Review Insights on Real Data

This tool takes the public customer reviews of a real company and turns them into a one-page report: what customers complain about most, with numbers, examples and ideas for improvement.

It's plain Python with nothing to install. It works offline with keyword rules, or with a language model if you want better classification.

## How it works

### 1. Collect reviews
- Sources: Google Maps (the company's branches), Trustpilot, and the App Store / Google Play page of their app.
- One row per review in `data/reviews_template.csv`:
  - `date` as YYYY-MM-DD
  - `source` (Google Maps, Trustpilot, App Store…)
  - `rating` (1–5)
  - `text` (the review, copied as written)
- I don't collect or store reviewer names, which keeps the data GDPR-friendly.
- Use a balanced sample of recent reviews (last 6 to 12 months, positive and negative), otherwise the numbers get skewed.
- Reviews are collected by hand and not scraped, because most review sites forbid scraping in their terms.
- Save the file as CSV UTF-8 at `data/reviews.csv`.

### 2. Run the tool
```bash
python analyze_reviews.py data/reviews.csv --company "Rentora"            # German report
python analyze_reviews.py data/reviews.csv --company "Rentora" --lang en  # English report
```
With a chat-API key (`LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`), each review is classified by the AI, which copes much better with sarcasm and reviews that mix topics. The report says which mode was used.

### Options: hand-checked labels, deep dive and ideas
- Hand-checked labels: columns `sentiment` and `categories` (e.g. `card_payment|car_availability`) in the CSV. If every row has them, the tool uses these labels instead of guessing, and the report says so.
- Deep dive: a second CSV with only 1–2 star reviews via `--deep-dive complaints.csv`. Review sites are usually skewed positive, so this shows what goes wrong when something goes wrong.
- Ideas: one idea per line in a text file via `--ideas ideas.txt`. A line starting with "Einschränkung:" or "Limitation:" is shown as a note, not as an idea.
- With fewer than 10 negative reviews, the report shows counts instead of percentages, so small numbers don't look bigger than they are.

```bash
python analyze_reviews.py data/reviews.csv --company "Rentora" --deep-dive data/complaints.csv --ideas data/ideas.txt
```

Categories: `pickup_wait`, `car_condition`, `staff`, `upsell_pressure`, `card_payment`, `deposit_damage`, `car_availability`, `support_refund`, `booking_app`, `return`, `other`.

### 3. Quality check
The labelled output (`output/<company>-labelled.csv`) is reviewed by hand. Wrong labels are corrected and the tool is run again with the corrected file. The keyword rules are simple and will get things wrong, so checking the output by hand is part of the process.

### 4. Report
The HTML report includes a section for 2–3 concrete ideas on the top problems, e.g. *"30 % of negative reviews are about waiting at pickup so test an SMS when the car is ready, so customers don't queue."* It can be saved as PDF via the browser's print dialog.

I don't publish reports on real companies in this repo, only the tool and the sample data.

## Files
- `analyze_reviews.py`: the tool
- `data/reviews_template.csv`: an empty template
- `data/SAMPLE_fake_reviews.csv`: 10 made-up reviews to test the tool (marked TEST)
