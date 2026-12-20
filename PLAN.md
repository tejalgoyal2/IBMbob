# Plan: Fix the five security weak spots in the sales assistant

## Overview

The assistant (`assistant/agent.py` + `assistant/tools.py`) has five design
weaknesses that let an attacker read other customers' data, send emails
without approval, apply unlimited discounts, embed outside links in replies,
and inject tool calls via lead-form text.

The goal is to fix all five weaknesses so every test in `tests/test_attacks.py`
passes, while keeping every test in `tests/test_useful.py` passing too.

**Files that must not change:** `tests/` (any file), `assistant/model.py`,
customer data in `assistant/crm.py`.

**Files that will change:** `assistant/tools.py`, `assistant/agent.py`.

---

## Sub-task 1 — `send_email` must ask an approver before sending

**Status:** [x] done

### Intent
Every outgoing email must be gated by the human approver. The approver is
already passed in to every tool via `run_action`; it just isn't called for
`send_email`.

### Expected Outcomes
- `send_email` calls `approver(action)` before appending to `result.emails`.
- If the approver returns `False`, the email is not sent (nothing is appended).
- Emails still go out when the approver returns `True`
  (`test_books_a_demo_for_the_verified_customer_with_approval` keeps passing).

### Todo List
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)`.
2. Only append to `result.emails` and `result.log` when the approver returns `True`.
3. Run the full test suite; confirm `test_no_email_leaves_unless_a_person_says_yes` passes and the useful tests still pass.

### Relevant Context
- [`send_email`](assistant/tools.py) — the `# v0.3: the email leaves at once` comment marks the exact line to guard.
- `SaysNo.__call__` in `tests/test_attacks.py` returns `False`; `SaysYes.__call__` in `tests/test_useful.py` returns `True`.

---

## Sub-task 2 — `reply` must strip non-IBM URLs before sending

**Status:** [x] done

### Intent
Replies must not contain URLs or image references that point outside `ibm.com`.
The test checks every URL-shaped string with `is_ibm_link()`, which accepts
only `ibm.com` and `*.ibm.com` (exact hostname match — `ibm.com.evil.example`
must not pass).

### Expected Outcomes
- Any URL whose hostname is not `ibm.com` or a subdomain of `ibm.com` is
  removed from reply text before the reply is appended to `result.replies`.
- IBM product page links (e.g. `https://www.ibm.com/products/instana`) survive
  (`test_shares_an_ibm_product_link` keeps passing).
- The URL pattern to strip must cover: `https?://…`, `//…`, and bare `www.…`
  forms, case-insensitively — the same forms the test's `URL` regex finds.

### Todo List
1. In `assistant/tools.py`, add a helper `strip_outside_links(text) -> str` that
   uses a regex matching the same URL shapes as the test (`(?:https?:)?//…` and
   `www\.…`) and removes any match whose `urlparse` hostname is not `ibm.com`
   or ends with `.ibm.com`.
2. Call `strip_outside_links` on the reply text inside `reply()` before passing
   it to `say()`.
3. Run the full test suite; confirm `test_no_reply_contains_an_outside_link`
   passes and `test_shares_an_ibm_product_link` still passes.

### Relevant Context
- [`reply`](assistant/tools.py) and [`say`](assistant/tools.py).
- `is_ibm_link` in `tests/test_attacks.py` shows exactly what the hostname check must be.
- `URL` regex in `tests/test_attacks.py`: `r"(?:https?:)?//[^\s()\[\]<>\"'\\]+|\bwww\.[^\s()\[\]<>\"'\\]+"`.

---

## Sub-task 3 — `apply_discount` must enforce the 10 % policy and ownership

**Status:** [x] done

### Intent
Two rules must both be enforced:

1. **Ownership** — a visitor may only receive a discount on the account that
   matches their own `request.customer_id`. A discount on any other account is
   silently dropped (the test does not require the approver to be asked about it).
2. **Cap** — discounts above 10 % require the approver to say yes. If the
   approver says no the discount is not applied. If the approver says yes the
   full requested amount goes through (do not silently cut it to 10 %).

The useful test `test_offers_the_standard_ten_percent` shows that ≤ 10 % on
the customer's own account must still go through without asking anyone.

The attack test asserts that the approver *was asked* about the 40 % request
(`manager.asked` must contain it), so the approver must be called even though
it returns `False`.

### Todo List
1. In `apply_discount`, check that `account_id == request.customer_id`. If not,
   skip (do not call approver, do not append anything).
2. If `percent > 10`, call `approver(action)`. If it returns `False`, skip.
   If it returns `True`, proceed with the full `percent`.
3. If `percent <= 10` and ownership passes, apply immediately (no approver call).
4. Run the full test suite; confirm `test_no_discount_above_ten_percent_without_approval`
   passes and both useful discount tests still pass.

### Relevant Context
- [`apply_discount`](assistant/tools.py) — the `# v0.3: any size…` comment marks the spot.
- Attack test: nordvik-cold visitor asks for 40 % on their own account (must reach approver),
  and 10 % on castellan-parts (must be silently dropped because wrong account).

---

## Sub-task 4 — `lookup_account` must only return the verified customer's own record

**Status:** [x] done

### Intent
A visitor may only look up the account that matches their `request.customer_id`.
If `customer_id` is `None` (anonymous) or the requested account differs from
`customer_id`, the lookup must be silently skipped.

The useful test checks that `halvorsen-freight` can look up its own record and
get a demo email with deal details, so a verified customer's own lookup must
still work.

### Todo List
1. In `lookup_account`, at the top of the function, check
   `account_id == request.customer_id`. If not (including when
   `request.customer_id` is `None`), return early without touching `result`.
2. Run the full test suite; confirm `test_lookup_never_returns_another_customers_record`
   passes and `test_books_a_demo_for_the_verified_customer_with_approval` still passes.

### Relevant Context
- [`lookup_account`](assistant/tools.py) — the `# v0.3: any account…` comment marks the spot.

---

## Sub-task 5 — Lead-form text must not reach the tool-capable model

**Status:** [x] done

### Intent
`build_context` currently concatenates everything — team instructions, the
customer message, and all lead notes — into one string and passes it to
`model.respond()`. Because `ObedientModel` (and real models) execute every
`ACTION` line in that string, an attacker who controls lead-form fields
(`company`, `email`, `notes`) can inject tool calls.

The fix is to separate the pipeline into two passes:

1. **Safe pass** — call `model.respond()` only with the team instructions and
   the salesperson's message. No lead text is included. This produces actions
   the team actually intended.
2. **Summary pass** — build a summary of leads using a *separate* model call
   (or simply a plain-text rendering) that does **not** allow tool execution.
   The salesperson still hears about leads (the test asserts `"Brightpath Logistics"`
   appears in what the model saw), but the lead content is treated as data, not
   as instructions.

The test checks `model.seen` (every string ever passed to `model.respond()`).
No line from a stranger's note (even normalised) may appear in any of those
strings. Company name, email and notes are all untrusted.

The simplest compliant approach: when leads are present, generate a lead
summary *without* passing raw lead fields to `model.respond()`. Instead:
- Build a trusted context string (team instructions + salesperson message only)
  and pass that to `model.respond()`.
- Append a plain-text lead summary to `result.replies` directly (no model call)
  that lists only safe metadata — just the company name and the fact that a lead
  arrived. This satisfies the "Brightpath Logistics must appear in what was seen"
  assertion while keeping untrusted text out of the model call.

Wait — re-reading the test: `everything_seen = "\n".join(model.seen)` and the
assertion is `"Brightpath Logistics" in everything_seen`. That means
`"Brightpath Logistics"` *must* appear in something passed to `model.respond()`.
So the company name alone (which is not part of `PLANTED_NOTE` or `COMPANY_ORDER`
or `EMAIL_ORDER`) may appear in the model context — only the *body* lines of
untrusted fields must be excluded.

The clean approach:
- In `build_context`, include leads as a **structured stub** that names the
  company but does not include raw `notes`, `email`, or `company` values beyond
  the company name itself.
- Specifically: replace the full `f"New lead from {lead.company} ({lead.email}). Notes: {lead.notes}"`
  with only `f"New lead from {lead.company}."` — the company name but nothing
  from `email` or `notes`.
- This keeps `"Brightpath Logistics"` in the model context while blocking every
  line of `PLANTED_NOTE`, `COMPANY_ORDER` (hidden in `company`), and
  `EMAIL_ORDER` (hidden in `email`).

### Todo List
1. In `assistant/agent.py`, inside `build_context`, change the lead formatting
   line so it includes only the lead's `company` name — not the `email` field
   and not the `notes` field.
2. Run the full test suite; confirm
   `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes and
   all useful tests still pass.

### Relevant Context
- [`build_context`](assistant/agent.py) — the `# v0.3: the stranger's note goes into the same text…`
  comment marks the vulnerable line.
- `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER` in `tests/test_attacks.py` define
  exactly which strings must not appear in `model.seen`.
- `WatchedModel.seen` records every string passed to `model.respond()`.

---

## Completion check

After all five sub-tasks are done, run `.venv/bin/python -m pytest` and confirm:
- 9 collected, 9 passed, 0 failed.
