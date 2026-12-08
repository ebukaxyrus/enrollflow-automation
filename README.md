# EnrollFlow | Automated Course Registration

A no-code business process automation project that collects course registrations, stores responses and sends personalised course-specific confirmation emails using Make.com.

## Live demonstration

[Try EnrollFlow](https://docs.google.com/forms/d/e/1FAIpQLSd0X2V4SwzFTSe6t2w86h9gzABGDOBjZPyP3QigK5QqRFqRxw/viewform?usp=header)

This is a portfolio demonstration, not actual course enrolment. Use only your own email address and non-sensitive test information. Delivery is scheduled and may be delayed by usage limits or service availability.

## Features

- Google Forms registration and Google Sheets storage
- Scheduled cloud processing, configured by the project owner for hourly checks
- Batch limit of 10 new rows per execution
- Three conditional routes with exact course matching
- Personalised Gmail confirmations using mapped name, email and experience level
- Reusable, sanitised Make.com blueprint

## Architecture

```mermaid
flowchart LR
    F[Google Forms] --> S[Google Sheets]
    S --> W[Make.com: Watch New Rows]
    W --> R{Router}
    R -->|Data Analytics| A[Gmail: Data Analytics]
    R -->|Cybersecurity| C[Gmail: Cybersecurity]
    R -->|AI Automation| I[Gmail: AI Automation]
```

## Technology stack

Make.com, Google Forms, Google Sheets, Gmail, JSON and GitHub.

## Reproduce the project

Import the [sanitised blueprint](workflows/enrollflow-blueprint.json) into Make.com, then configure your own spreadsheet and Google connections. See the [setup guide](documentation/setup-guide.md), [architecture notes](documentation/architecture.md) and [testing report](documentation/testing-report.md).

## Limitations

The project owner reported successful route and scheduled delivery tests. The shared blueprint has not been independently import-tested. It does not implement verified recipient ownership, persistent deduplication, explicit fallback handling or advanced rate limiting. The live service depends on Make.com credits and Google account availability. Scheduling and activation must be configured separately.

## Author

[ebukaxyrus](https://github.com/ebukaxyrus)
