# 🚀 course-autopilot

> **Full automation pipeline for online course enrollment, certification, and student management — zero manual work.**

---

## 📖 Overview

`course-autopilot` is an end-to-end automation system that handles the entire student lifecycle — from the moment a purchase is made to the final certificate being delivered. It eliminates 11 critical manual bottlenecks that cost time, cause errors, and hurt the student experience.

---

## ❌ The Problem

Most online course businesses run on manual operations:

- Copying purchase data into Excel by hand
- Sending welcome emails one by one
- Forgetting to share group links
- Manually checking 30-day completion dates
- Grading tests by hand
- Designing and emailing certificates manually

This leads to **errors, delays, unhappy students, and burned-out admins.**

---

## ✅ The Solution — 11 Levels of Automation

| Level | What Gets Automated |
|-------|-------------------|
| 1 | Purchase data auto-saved to Google Sheet |
| 2 | Welcome email auto-sent after purchase |
| 3 | Admin notified via Slack on new enrollment |
| 4 | Course group link auto-sent to student |
| 5 | 30-day timer starts from enrollment date |
| 6 | Certification test link auto-sent on Day 30 |
| 7 | Reminder email auto-sent on Day 25 |
| 8 | Test responses auto-captured in Google Sheet |
| 9 | Score auto-calculated → Pass/Fail decided |
| 10 | Certificate auto-generated & emailed on Pass |
| 11 | Retry email + new test scheduled on Fail |

---

## 🔄 Automation Flow

```
Student Purchase
      │
      ▼
📊 Data → Google Sheet          (Level 1)
      │
      ▼
📧 Welcome Email Sent           (Level 2)
      │
      ▼
🔔 Admin Slack Notification     (Level 3)
      │
      ▼
🔗 Group Link Emailed           (Level 4)
      │
      ▼
⏱️ 30-Day Timer Starts          (Level 5)
      │
   [Day 25]
      ▼
📧 Reminder Email Sent          (Level 7)
      │
   [Day 30]
      ▼
📝 Test Link Auto-Sent          (Level 6)
      │
      ▼
📋 Response Auto-Captured       (Level 8)
      │
      ▼
🧮 Score Auto-Calculated        (Level 9)
      │
   ┌──┴──┐
 PASS   FAIL
   │       │
   ▼       ▼
🏆 Cert  📧 Retry Email
  Sent   + New Test Scheduled
(Lvl 10)   (Level 11)
```

---

## 🛠️ Tools & Stack

| Tool | Purpose |
|------|---------|
| **Google Sheets** | Central data store for all student records |
| **Gmail / Email Service** | Automated email delivery |
| **Slack** | Admin notifications |
| **Google Forms** | Test submission & response capture |
| **Make / Zapier / n8n** | Workflow automation (triggers & actions) |

---

## ⚡ Key Benefits

- **Zero manual data entry** — everything logs automatically
- **Instant communication** — emails sent within seconds of trigger events
- **No missed follow-ups** — timers and schedulers handle every deadline
- **Consistent student experience** — every student gets the same flow
- **Scalable** — works for 10 students or 10,000

---

## 🚀 Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/yourusername/course-autopilot.git
   cd course-autopilot
   ```

2. **Set up your Google Sheet** with the following columns:
   - Student Name, Email, Purchase Date, Enrollment Date, Test Status, Score, Pass/Fail, Certificate Sent

3. **Import workflows** from the `/workflows` folder into your automation tool (Make/Zapier/n8n)

4. **Configure environment variables:**
   ```env
   GOOGLE_SHEET_ID=your_sheet_id
   SLACK_WEBHOOK_URL=your_webhook_url
   EMAIL_FROM=your@email.com
   SMTP_HOST=smtp.yourprovider.com
   PASSING_SCORE=70
   TEST_DELAY_DAYS=30
   RETRY_DELAY_DAYS=7
   ```

5. **Test each level individually** before enabling the full pipeline

---

## 📊 Impact

| Metric | Before | After |
|--------|--------|-------|
| Data entry time | 30+ min/day | 0 min |
| Welcome email delay | Hours/days | < 1 min |
| Missed group link sends | Common | Never |
| Certificate delivery | 2–5 days | Instant |
| Admin workload | High | Minimal |

---
