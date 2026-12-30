---
name: torre-reach
description: Use when a recruiter wants to attract candidates to a Torre opening with a paid service (on Torre, or beyond Torre on social media and job boards), asks what it would cost, or wants to change or stop an active service.
---

# Paid candidate attraction services

## Overview

`attract-on-torre` attracts candidates on Torre. `attract-beyond-torre` attracts them beyond Torre, on social media and job boards. Their names, descriptions and prices depend on the account: use the ones `listAttractionOptions` returns. Both spend from the account balance. Quotes are read-only and free; activation needs the user's explicit approval of the quoted amount.

## When to Use

- "How much would it cost to boost this opening for a week?"
- "Promote my job beyond Torre, budget 200 dollars."
- "Stop the campaign on the Designer role."

## Workflow

### 1. Check the opening and options

Call `getOpening` and confirm it is published, or will be. Call `listAttractionOptions` to see which services are available for this account, and use the names it returns with the user.

### 2. Quote

Call `getAttractionServicesQuote` with the explicit `services` the user chose. `services` is required. A quote does not publish, reserve funds or activate anything. Requote if the selection changes. Call `getBalance` to show whether the account has enough balance.

### 3. Ask for approval

Show the services, duration, the quoted amount and the current balance. Ask for a clear yes to that amount. If the balance is short, the user can top up on Torre; only create a checkout with `createTopUp` if they ask, and never complete a payment for them.

### 4. Activate

Call `activateAttractionServices` only after the yes, with exactly the quoted `services` and `dailyBudget`. Then read the campaign with `getAttractionServices` and report its status.

### 5. Change or stop

To stop, call `stopAttractionServices` after the user confirms. Read `getAttractionServices` again to confirm it stopped and will not renew.

## Rules

- No activation, top-up or renewal without the user's explicit approval of the amount in this conversation.
- Never retry `activateAttractionServices` after an unclear result. Read `getAttractionServices` first.
- Don't describe prices from memory; use the quote and `getPricing`.
