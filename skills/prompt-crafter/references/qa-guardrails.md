# QA guardrails

## 1. Sensitive-data guard

| Look for | Example | Replace with |
|---|---|---|
| Passwords, OTPs, PINs | `pass: Test@123` | `[PASSWORD]` |
| API keys, tokens, JWTs, cookies, session IDs | `sk-live-…`, `eyJhbGci…`, `Bearer …` | `[API_KEY]`, `[AUTH_TOKEN]` |
| Private keys, certificates | `-----BEGIN PRIVATE KEY-----` | `[PRIVATE_KEY]` |
| Connection strings, DB credentials | `postgres://user:pwd@host:5432/db` | `[DB_CONNECTION_STRING]` |
| Cloud keys | `AKIA…` (AWS), service-account JSON | `[CLOUD_ACCESS_KEY]` |
| Phone numbers | `9876543210` | `[TEST_USER_PHONE]` (keep the format note, e.g. "10-digit") |
| Emails of real people | `rahul@company.com` | `[USER_EMAIL]` |
| Names, addresses, IDs (Aadhaar, PAN, SSN, passport) | — | `[CUSTOMER_NAME]`, `[ADDRESS]`, `[GOVT_ID]` |
| Card, UPI, bank details | `4111 1111 …`, `name@upi` | `[CARD_NUMBER]`, `[UPI_ID]` |
| Internal hosts/URLs, IPs | `admin.internal.company.com`, `10.0.3.12` | `[INTERNAL_BASE_URL]`, `[INTERNAL_IP]` |
| Order/user/subscription IDs from production | `ORD-88213` | `[ORDER_ID]` |

Rules:
- Keep the *shape* of masked data when it matters for testing ("valid 10-digit mobile", "expired JWT").
- Publicly documented test values (e.g. a payment provider's published test card) may stay if the user says they are test values.
- If a live secret appears, add one line under 🔒 Masked suggesting the user rotate it, since it has already been exposed in plain text.

## 2. Anti-hallucination block (QA / code / data / technical)

Adapt and add to the prompt:

```
Grounding rules:
- Use only the information I have provided. Do not invent locators, element IDs, API endpoints, request/response fields, status codes, business rules, config keys, or library methods.
- Where something is not given, write it as a clearly marked ASSUMPTION or use a TODO placeholder instead of guessing.
- End with a list of open questions I should confirm with the developer/PM.
- If a requirement looks contradictory or untestable, point it out instead of picking one.
- For code: use only APIs that exist in [library + version]; if unsure a method exists, say so.
```

## 3. Tool-ready output formats

| Destination | Ask the AI for |
|---|---|
| **Jira (bug)** | Summary, Environment, Preconditions, Steps to Reproduce, Expected Result, Actual Result, Severity, Priority, Labels, Component, Attachments needed |
| **Jira Xray (manual test CSV)** | Test Summary, Test Type (Manual), Action, Data, Expected Result, Requirement Key, one step per row with the same Test Summary |
| **TestRail (CSV)** | Title, Section, Type, Priority, Preconditions, Steps, Expected Result, References |
| **Zephyr Scale (CSV)** | Name, Objective, Precondition, Priority, Test Script (Step-by-Step): Step, Test Data, Expected Result, Coverage (issue key) |
| **Excel / Google Sheets** | Clear header row, one test per row, no merged cells, IDs like TC_001 |
| **Gherkin / BDD** | `Feature`, `Background`, `Scenario` / `Scenario Outline` with `Examples` table, Given/When/Then only |
| **Postman** | Collection v2.1 JSON or a request list: method, URL with `{{baseUrl}}`, headers, body, tests (pm.test) |
| **Traceability** | Add a Requirement/Story ID column and a coverage summary: requirement → test case IDs |

Use comma-separated CSV with quoted fields when the user will import directly; tell the AI to escape commas and line breaks inside steps.
