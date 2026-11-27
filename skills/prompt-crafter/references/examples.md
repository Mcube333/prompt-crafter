# Worked examples

## Example 1: Create mode (casual input)

**User:** "bro i need test cases for login page with otp, mobile and email both, also check wrong otp and resend, give in table"

**Understood as:** You want a prompt that generates a table of test cases for a login page supporting OTP via mobile and email, including wrong-OTP and resend scenarios.

**Your prompt (Detailed):**
```
Role: You are a senior QA engineer.

Context: I am testing a login page where users can log in with an OTP sent to either their mobile number or their email address.

Task: Write test cases covering:
1. Successful login via mobile OTP
2. Successful login via email OTP
3. Wrong OTP entered (including repeated wrong attempts)
4. Resend OTP (timer, limits, old OTP becoming invalid)
5. Negative and boundary cases for mobile and email input (invalid format, empty, too long)
6. OTP expiry

Output format: A table with columns: ID | Title | Preconditions | Steps | Test Data | Expected Result | Priority (P0/P1/P2).

Constraints: Use only the behaviour described above. If a rule is unknown (e.g. resend limit, OTP expiry time), write it as an assumption in a separate "Assumptions" list instead of guessing silently.

If anything is unclear, ask me before answering.
```

**Context check:** login page ✅ · OTP ✅ · mobile ✅ · email ✅ · wrong OTP ✅ · resend ✅ · table format ✅

**Assumptions:** Platform not stated, so kept generic. Added OTP expiry and input validation since they are standard for OTP login.

**Quality score:** Clarity 5 · Completeness 4 · Specificity 4. Add the real resend limit and OTP expiry time to make it 5/5.

## Example 2: Improve mode

**User's prompt:** "Write a good email to my manager about leave"

**What I changed and why:**
- Added the dates, reason and handover placeholders, because "about leave" doesn't tell the AI what to say.
- Set tone and length, because "good" is not measurable.
- Asked for a subject line, because emails need one.

**Improved prompt:**
```
Write a short, polite email to my manager, [manager name], requesting leave from [start date] to [end date] for [reason].
Mention that [colleague name] will cover [tasks] and that I will be reachable on [phone/email] for urgent issues.
Tone: professional and friendly. Length: under 120 words. Include a subject line.
```

## Example 3: Sensitive data and contradictions

**User:** "make prompt to write api tests for /login, token is eyJhbGciOiJIUzI1NiJ9.abc, user 9876543210, otp valid 5 min. Later in spec otp expires after 10 min"

**🔒 Masked:** JWT → `[AUTH_TOKEN]` (it was pasted in plain text; consider rotating it) · phone → `[TEST_USER_PHONE]` (10-digit)

**⚠️ Conflicts / unclear:** OTP validity is 5 min in one place and 10 min in another. The prompt asks the AI to test both boundaries and flag the conflict.

**Prompt contains:** endpoint `/login`, placeholders, both expiry values as an open question, and the grounding block ("don't invent response fields or status codes; mark assumptions").

## Example 4: Template mode

**User:** "i need same test case prompt every sprint for different features"

**Template (excerpt):**
```
Write test cases for {{feature_name}} on {{platforms}}.
Requirements:
"""
{{prd_text}}
"""
Cover: {{test_types}}. Output as {{output_tool}} CSV with a Requirement ID column.
Grounding rules: use only the requirements above, mark assumptions, list open questions.
```
| Variable | Example | Default |
|---|---|---|
| `{{platforms}}` | iOS, Android, mweb | web |
| `{{test_types}}` | positive, negative, boundary | positive, negative, boundary, edge |
| `{{output_tool}}` | Xray | Excel |
