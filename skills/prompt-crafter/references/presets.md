# Task presets

For each task type, these are the slots that most often get missed. Check them in addition to the general slots.

## QA: test cases from a requirement
Feature/PRD text, platforms (web/mweb/iOS/Android), user types and states, test types (positive, negative, boundary, edge), priority, A/B variants, analytics events, output columns (ID, Title, Preconditions, Steps, Expected, Priority), count or coverage target.

## QA: bug report
Environment, build/app version, device/browser, preconditions, exact steps, expected vs actual, frequency, severity/priority, evidence (screenshots, logs, HAR), affected users.

## Code / automation
Language, framework and versions, existing patterns to follow, file names, inputs and outputs, error handling, tests to include, what must not change, how to run/verify.

## Debugging / RCA
Symptom, error message or logs, when it started, recent changes, what was already tried, environment, expected behaviour, output wanted (root cause + fix + prevention).

## Email / message
Recipient and relationship, purpose, key points, desired action, tone, length, channel (email/Slack/WhatsApp), things to avoid saying.

## Resume / LinkedIn / cover letter
Target role and level, job description, real achievements with numbers, skills to highlight, length, ATS keywords, tone. Never invent achievements.

## Interview prep
Role, level, company, topics, format (mock interview, Q&A list, quiz), answer style (STAR), difficulty, feedback wanted.

## Data analysis
Data description or sample, columns, question to answer, tools (Excel, SQL, Python), output (table, chart, summary), assumptions about missing data.

## Learning / explanation
Current level, goal, preferred style (analogies, examples, step-by-step), depth, practice questions wanted.

## Content / writing
Audience, platform, purpose, key message, length, tone, structure, call to action, words or claims to avoid.

## Image generation
Subject, style, setting, lighting, colours, mood, composition/camera angle, aspect ratio, text in the image (exact wording).

---

# More QA presets

## API testing
Endpoint(s), method, auth type (use placeholders), request/response samples or spec (OpenAPI, cURL, Postman), status codes, positive/negative/boundary, schema/contract checks, idempotency, rate limits, error messages, tool (REST Assured, Postman, Karate, pytest), environment variables.

## Performance testing
Tool (k6, JMeter, Gatling), scenario (load, stress, spike, soak), target endpoints or user journey, virtual users, ramp-up, duration, think time, thresholds (p95 latency, error rate), test data volume, environment limits, report format.

## Accessibility
Standard and level (WCAG 2.2 AA), platform (web, iOS VoiceOver, Android TalkBack), pages/screens, checks (keyboard navigation, focus order, contrast, labels, alt text, screen reader announcements, dynamic content), tools (axe, Lighthouse), output with WCAG criterion per issue.

## Security basics (authorised testing only)
Scope and permission, area (auth, session, input validation, access control, data exposure), OWASP category, test accounts with different roles, what's out of scope, safe non-destructive checks, reporting format with severity.

## Mobile / Appium
Platforms and OS versions, devices/emulators, native vs hybrid vs mweb, app build, permissions, gestures, interruptions (calls, background/foreground, network loss), deep links, orientation, locator strategy, framework (Appium java-client, TestNG).

## BDD / Gherkin
Feature, user roles, business rules, data variations for Scenario Outline, tags (@smoke, @regression), step reuse with existing step definitions, language (Gherkin keywords only).

## Test plan / strategy
Scope in/out, features, platforms, test types and levels, environments, test data, entry/exit criteria, risks and mitigations, tools, schedule, roles, defect workflow, metrics, sign-off.

## Regression scoping (from PR / change)
PR description or diff summary, changed modules/files, dependencies, past bugs in the area, critical user journeys, time available, output as must-run / should-run / skip with reasons.

## Test data generation
Entities and fields, valid/invalid/boundary values, volume, relationships, format (SQL inserts, JSON, CSV), database type, masking (no real customer data), cleanup steps.

## Analytics event audit
Tracking spec, platform(s), analytics tool (MoEngage, GA4, Amplitude, Mixpanel), events and attributes expected, captured data source (export, HAR, debug view), checks (missing/extra events, attribute types, enum values, duplicates, order, PII), output as findings table.

## AI / LLM feature testing
Feature and model behaviour, inputs, what "correct" means (properties, not exact text), safety/PII checks, hallucination checks, consistency across runs, latency/cost limits, evaluation metrics, golden dataset.

## Exploratory testing charter
Target area, mission ("Explore … with … to discover …"), time box, personas, risks and heuristics (e.g. SFDPOT, CRUD, interruptions), notes format, bugs/questions/ideas output.

## Release sign-off
Build/version, scope tested, platforms, pass/fail/blocked counts, open bugs by severity, known risks, go/no-go recommendation, audience (team, manager, Slack), length.
