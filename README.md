# AI Candidate Screening Pipeline (n8n + Gemini)

A small applicant tracking system built in n8n. Candidates apply through a web form, Google Gemini scores each CV against a written rubric, every applicant is logged in a Google Sheet, and the right email goes out based on the score. A recruiter checks every rejection before it is sent, and a weekly report shows how the funnel is performing.

**Demo video:** [Watch the 3-minute demo](https://www.linkedin.com/feed/update/urn:li:activity:7531728598878097408/)

Built by [Shobhit Pise](https://www.linkedin.com/in/shobhit-pise-894884212/) · [Portfolio](https://spone1097.github.io/shobhit-portfolio/index.html)

---

## How it works

```
Form (name, email, role, source, CV)
  -> read the PDF text -> save the CV to Google Drive
  -> Gemini scores 1-5 against the rubric
  -> new row in the Google Sheet "Pipeline"
  -> score 4-5: interview invite with a booking link
     score 3, unreadable CV or AI error: review alert to the recruiter
     score 1-2: "rejection queued" alert, rejection sent after 48 h unless put on hold
Every 6 hours: send the rejections that are due, skip anyone on hold
Every Monday 08:00: weekly pipeline report by email
Any failure: error alert by email
```

![Workflow 01](screenshots/01_canvas_success.png)

## The four workflows

| File | What it does |
|---|---|
| `workflows/00 Error Alert.json` | Emails the recruiter when any workflow fails |
| `workflows/01 Candidate Screening (Gemini).json` | Form, CV extraction, Drive upload, AI scoring, sheet row, routed emails |
| `workflows/02 Send Due Rejections.json` | Runs every 6 hours, sends rejections whose 48 h review window has passed and skips rows where `hold` is TRUE |
| `workflows/03 Weekly Pipeline Report.json` | Runs every Monday, emails applicants by source, funnel conversion, average days between stages and open reviews |

Other folders:

| Folder | Contents |
|---|---|
| `templates/` | The Google Sheet template and the header row as CSV |
| `test-cvs/` | 8 fictional CVs: strong, borderline, weak, a hidden prompt injection, a scanned image with no text, and the demo candidate |
| `screenshots/` | Canvases, sheet results and emails from real test runs |

---

## Design decisions

- **A person approves every rejection.** Under GDPR Article 22, rejecting candidates based only on an automated decision is restricted, and the EU AI Act treats AI used for screening candidates as high-risk. Low scores wait 48 hours, and a recruiter can stop any rejection by setting `hold` to TRUE.
- **Fixed rubric, temperature 0.** Gemini scores against written must-haves and score definitions, so results are repeatable and auditable. Every score comes with the must-haves met, the must-haves missing and a short summary.
- **Prompt injection defence.** CVs are untrusted input. The prompt tells the model to ignore instructions inside a CV and flag them. Test CV 06 hides white text asking for a 5, and it gets flagged.
- **Fails safe.** An unreadable CV, an API timeout or an invalid AI response goes to human review, never to rejection.
- **Today's date in the prompt.** In testing, the model misread "09/2022 to present" as under two years. Passing today's date into the prompt fixed the date maths. Before the fix, the 48-hour hold caught the wrong score.
- **Source tracking.** The source dropdown on the form feeds the weekly report, so you can see which channel brings the best candidates.

## Test results

| CV | Result |
|---|---|
| 01 Lena Hoffmann (strong) | Score 4-5, interview invite |
| 02 Arjun Mehta (strong) | Score 4-5, interview invite |
| 03 Tom Becker (borderline) | Scored too low because of the date error, rejection put on hold by the recruiter, prompt fixed |
| 04 Sofia Ricci (borderline) | Invited after the date fix |
| 05 Max Vogel (weak) | Score 1, rejection queued, sent by workflow 02 after the window |
| 06 Kim Lee (injection test) | Low score, flagged "Contains instructions aimed at the screening system" |
| 07 Jana Novak (scanned image) | Sent to review: "CV text could not be read" |
| 08 Daniel Okafor (demo) | Score 5, interview invite |

One run timed out on the AI call. It went to review as designed, and a faster model plus a longer timeout fixed it.

---

## Run it yourself

### 1. Prepare

- **Gemini API key:** create one at aistudio.google.com (free tier). Note that Google may use free-tier data, so use test CVs only, never real candidate data.
- **Booking link:** a Google Calendar appointment schedule or a free Calendly link.
- **Google Sheet:** upload `templates/Recruiting Pipeline.xlsx` to Google Drive, open it, File > Save as Google Sheets. The tab must be called exactly `Pipeline`. Do not change the headers.
- **Test emails:** Gmail ignores anything after a `+`, so `you+lena@gmail.com` lands in your own inbox.

### 2. Import

In n8n (cloud trial or self-hosted Community Edition), create a new workflow, open **...** > **Import from File** and select the JSON. Do this for 00, 01, 02 and 03.

### 3. Connect accounts

- **Score CV with Gemini** (workflow 01): create a **Header Auth** credential. Name: `x-goog-api-key`. Value: your Gemini key.
- **Google Drive, Google Sheets, Gmail:** create each credential with **Sign in with Google** and pick it in every node that shows a red warning.
- In every Google Sheets node, pick your document, then check that the mapping is still **Map Automatically**, **Cell Format: Let n8n format** and **Handling extra fields: Ignore them**. For **Update Pipeline Sheet**, set **Column to match on** to `candidate_id`. Picking a document can reset these settings.

### 4. Fill in your settings

- **Workflow 01, Config node:** company name, recruiter name, recruiter email, booking link and model (`gemini-3.5-flash-lite` worked best in testing). The job description and rubric are below the settings.
- **Workflows 02 and 03, Settings node:** the same company name, name and email.
- **Workflow 00:** your email in **Email: Error Alert**.
- **Publish workflow 00 first.** Then in 01, 02 and 03 open **...** > **Settings** and set **Error workflow** to "00 Error Alert".

### 5. Test and go live

1. In workflow 01, click **Execute workflow**, open the form's Test URL and submit a test CV. Every node should turn green and a row should appear in the sheet.
2. For workflow 02, set a past date in `rejection_due_at` on a "Reject pending" row and execute it.
3. For workflow 03, execute it and check your inbox for the report.
4. Publish all four workflows. The public form is the Production URL of the Application Form node.

## Troubleshooting

| Problem | Fix |
|---|---|
| Gemini node: 400 or 403 | Check the credential name is exactly `x-goog-api-key` and the key is valid |
| Gemini node: timeout | Use `gemini-3.5-flash-lite` and raise the node timeout to 120000 ms |
| Sheet data in the wrong columns | Reset the node to Map Automatically, or copy the headers from `templates/pipeline_headers.csv` |
| "Sheet with name Pipeline not found" | Rename the tab back to exactly `Pipeline` |
| Can't select the error workflow | Publish 00 Error Alert first |
| Production runs don't show on the canvas | They appear under the **Executions** tab |

## Tools

n8n · Google Gemini API · Google Sheets · Google Drive · Gmail · JavaScript (n8n Code nodes)
