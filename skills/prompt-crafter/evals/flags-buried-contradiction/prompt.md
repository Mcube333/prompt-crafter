---
tags: [prompt-crafter]
max_turns: 5
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

hey need a prompt for test cases for our subscription renewal feature, spec below. table format pls

Subscription Renewal - PRD v0.3

1. Overview
Users on monthly and annual plans should be renewed automatically on the billing date using the saved payment method.

2. Renewal and grace period
- Renewal is attempted at 00:30 IST on the billing date.
- If payment fails, the subscription moves to "Past due" and the user keeps full access for a grace period of 7 days.
- The payment is retried on day 1, day 3 and day 5 of the grace period.

3. Notifications
- Send a reminder email 3 days before the billing date.
- Notify the user promptly when a renewal payment fails.
- Send a confirmation email and in-app receipt after a successful renewal.

4. Plan changes
- Upgrades apply immediately with prorated billing.
- Downgrades apply from the next billing cycle.
- Users can cancel auto-renew at any time before the billing date.

5. Suspension
- If all retries fail, the subscription is suspended and access is restricted at 00:00 IST on the 6th business day after the original billing date.
- A suspended user can reactivate by paying the outstanding amount, which restores access immediately.

6. Out of scope
- Refunds, invoicing and tax calculation.
