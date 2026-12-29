# Palmcrest Dental Clinic | Appointment & Patient Feedback Automation

A rule-based automation system built with Make.com, Google Sheets, Google Forms and Gmail for a simulated dental clinic. It automates appointment reminders, post-visit feedback requests, and management escalation of low satisfaction ratings.

**Project:** TS Academy — AI & Automation Engineering, Aurora Cohort Assignment  
**Author:** Nnamdi Odii  
**Status:** Implemented and functionally tested (training prototype)

## Project overview

Manual appointment reminders and post-visit communication can be time-consuming and inconsistent. This project automates the patient communication cycle and records the notification state in Google Sheets so successful notifications are not repeatedly sent during normal reruns.

## System architecture

```mermaid
flowchart TD
    B[(Bookings worksheet)]
    B --> W1[Workflow 1: Search eligible tomorrow bookings]
    W1 --> R[Send appointment reminder]
    R --> U1[Set reminder_sent = Yes]
    U1 --> B
    B --> W2[Workflow 2: Search eligible completed visits]
    W2 --> F[Send feedback request + booking ID]
    F --> U2[Set feedback_sent = Yes]
    U2 --> B
    F --> P[Patient submits Google Form]
    P --> S[(Patients' Feedback worksheet)]
    S --> W3[Workflow 3: Watch New Rows]
    W3 --> D{Rating below 3?}
    D -->|1 or 2| M[Notify management]
    D -->|3, 4 or 5| N[No alert]
```

## Workflows

| Workflow | Trigger / schedule | Eligibility and outcome |
|---|---|---|
| 1 — Appointment Reminder | Daily at 08:00 | Next-day appointment, Booked or Confirmed, non-empty email, blank `reminder_sent`. Send reminder and set flag to Yes. |
| 2 — Patient Feedback Request | Daily at 08:00 | Previous-day appointment, Completed, non-empty email, blank `feedback_sent`. Send feedback form link and set flag to Yes. |
| 3 — Negative Feedback Alert | Every 15 minutes | Watch new Google Forms response rows; notify management only when the numeric rating is below 3. |

The feedback-request and alert scenarios are intentionally independent: patients may submit feedback long after the request email is sent.

### Workflow 1 — Appointment Reminder

![Make.com appointment reminder scenario: Search Rows, filter eligible bookings, send Gmail reminder, and update the booking row](screenshots/appointment-reminder.png)

*Appointment reminder scenario — active daily at 08:00.*

- Google Sheets **Search Rows** retrieves booking records.
- The filter implements two OR branches for Booked and Confirmed, each repeating the date, non-empty email and blank reminder flag checks.
- Gmail sends a personalized reminder with the appointment date, time, treatment and dentist.
- Google Sheets **Update a Row** uses the original row number, preserves other booking fields and writes `reminder_sent = Yes`.

Date expression: `formatDate(addDays(now; 1); "YYYY-MM-DD"; "Europe/Berlin")`.

### Workflow 2 — Patient Feedback Request

![Make.com patient feedback request scenario: Search Rows, filter completed visits, send Gmail feedback request, and update the booking row](screenshots/patient-feedback-request.png)

*Patient feedback request scenario — active daily at 08:00.*

- Search Rows retrieves bookings.
- The AND filter checks yesterday's appointment date, Completed status, an empty feedback flag and a non-empty email.
- Gmail sends the feedback form link and booking ID to the patient's email.
- Update a Row writes `feedback_sent = Yes` after sending the request.

Date expression: `formatDate(addDays(now; -1); "YYYY-MM-DD"; "Europe/Berlin")`.

The flag tracks the request email, not whether feedback has been submitted.

### Workflow 3 — Negative Feedback Alert

![Make.com negative feedback alert scenario: Watch New Rows, filter ratings below 3, and send a Gmail alert to management](screenshots/negative-feedback-alert.png)

*Negative feedback alert scenario — active every 15 minutes.*

- Google Forms collects Booking ID, a required 1–5 experience rating and optional comments.
- Watch New Rows polls the linked feedback worksheet.
- Numeric comparison `rating < 3` allows ratings 1 and 2 through.
- Gmail sends the booking ID, rating, comments and submission timestamp to the clinic management recipient.

## Functional validation

| Test | Result |
|---|---|
| Three eligible next-day bookings | Three reminder emails sent; three row updates evidenced. |
| Reminder scenario rerun | Zero bundles passed the filter. |
| Three eligible completed visits | Three feedback-request emails sent; three row updates evidenced. |
| Feedback-request scenario rerun | Zero bundles passed the filter. |
| Form response storage | Timestamp, booking ID, rating and comment recorded. |
| Rating 2 | Management alert delivered and captured. |
| Rating 3 | New response retrieved; numeric filter excludes 3. |
| Ratings above 3 | No management alert, confirmed during testing. |
| Scheduling | All three scenarios configured and activated in the project report. |

Read the [technical project report](docs/Palmcrest_Dental_Clinic_Automation_Project_Report.pdf) for screenshots, filters, database structure, test evidence and limitations. Results represent a training prototype rather than measured clinical outcomes.

## Repository structure

```text
.
├── README.md
├── blueprints/
│   ├── appointment-reminder.blueprint.json
│   ├── patient-feedback-request.blueprint.json
│   └── negative-feedback-alert.blueprint.json
├── docs/
│   └── Palmcrest_Dental_Clinic_Automation_Project_Report.pdf
├── examples/
│   ├── bookings-template.csv
│   └── feedback-schema.csv
└── screenshots/
    ├── appointment-reminder.png
    ├── patient-feedback-request.png
    └── negative-feedback-alert.png
```

## Reproduce the workflows

1. Create a Google spreadsheet with a **Bookings** worksheet and the ordered columns from [bookings-template.csv](examples/bookings-template.csv). Use `YYYY-MM-DD` dates and consistent booking statuses.
2. Create a Google Form with required Booking ID, required linear scale rating (1–5), and optional comments. Link responses to your spreadsheet and use or rename the response worksheet to **Patients' Feedback**. See [feedback-schema.csv](examples/feedback-schema.csv) for the expected column order; Google Forms creates its own response timestamp.
3. In Make, create three scenarios and import the corresponding JSON blueprints from the [blueprints directory](blueprints/).
4. Reconnect your authorized Google Sheets and Gmail accounts in every module. Select your spreadsheet, worksheet and range; replace the form URL placeholder in Workflow 2. Set the management recipient in Workflow 3.
5. For initial tests, use an inbox you control instead of mailing real patients. The sample email addresses use the reserved example.com domain. Change the sample appointment dates to tomorrow or yesterday relative to the test date.
6. Verify email field mappings, numerical conditions and original row-number mappings. The public feedback blueprint maps the intended patient email rather than the original hard-coded test recipient. Test again after re-binding the accounts.
7. For Watch New Rows, choose the intended starting position to avoid reprocessing historical submissions. Run the positive, negative, boundary and repeat-run tests.
8. Set the schedules described above and verify the Make account timezone. The source date expressions use Europe/Berlin; align it with the clinic's local operating timezone for a live deployment.

The blueprints are sanitized exports, not a fully configured production installation. The public copies have been JSON-validated, but were not reimported into Make after sanitization. Connection bindings, real addresses, spreadsheet IDs and the live form link have been removed or replaced; local account configuration is required.

## Tools

- Make.com — workflow orchestration
- Google Sheets — data storage, lookup and sent-state tracking
- Google Forms — feedback collection
- Gmail — automated notifications

## Limitations and future improvements

- A send can succeed while the following row update fails; durable send-state or transaction tracking can improve retry safety.
- New submission rows are tracked, not unique bookings; add booking validation or response-level alert tracking if required.
- Exact next-day/previous-day filters may miss records if a scheduled run fails or the status changes late.
- Confirm appropriate privacy controls, authorized recipients and access policies before using real patient records.
- Track performance over time to assess actual no-show rates, satisfaction and workload improvements.
