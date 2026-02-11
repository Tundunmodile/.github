Python Code Review Rules (Team Style Guide)
Guiding Principle

Write explicit, readable, defensive Python optimized for teams and long-term maintenance.
Clarity beats cleverness. Boring code is good code.

1. Readability & Intent

Rule: Code must be understandable without extra explanation.

In review

✅ Can I understand what this does in ~30 seconds?

❌ Reject clever tricks that reduce clarity

❌ Reject compressed logic that hides intent

# Good
is_admin_user = user.is_authenticated and user.role == "admin"

# Avoid
is_admin_user = user.is_authenticated & (user.role == "admin")

2. Naming Rules (Non-Negotiable)

Rule: Names must communicate intent and domain meaning.

Enforce

Full words (no abbreviations unless industry-standard)

No generic names (data, info, value, tmp)

Functions are verbs, variables are nouns

# Good
pending_invoice_total
calculate_monthly_revenue()

# Avoid
inv_amt
process()


Review question: If this name appeared in a log, would it still make sense?

3. Function Size & Responsibility

Rule: Functions do one thing.

Enforce

Prefer ≤ 20 lines (guideline, not dogma)

Extract logic early

Nested conditionals > 2 levels = review smell

def process_order(order: Order) -> None:
    validate_order(order)
    reserve_inventory(order)
    charge_payment(order)
    send_confirmation(order)

4. Explicit Safety & Validation

Rule: Validate inputs at boundaries. Fail fast and loudly.

Enforce

Guard clauses at the top of functions

No silent failures

No “this should never happen” paths

def withdraw(balance: Decimal, amount: Decimal) -> Decimal:
    if amount <= 0:
        raise ValueError("Withdrawal amount must be positive")

    if amount > balance:
        raise ValueError("Insufficient funds")

    return balance - amount


Reject

Bare except

Silent return None on error

Catching exceptions just to ignore them

5. Type Hints Are Mandatory for Public Code

Rule: Types are documentation and safety.

Enforce

Type hints on all public functions and methods

Explicit Optional[...]

No ambiguous return types

from typing import Optional

def find_user(user_id: UserId) -> Optional[User]:
    ...


Reject

def find_user(id):
    ...

6. None Handling Is Explicit

Rule: None is never assumed safe.

Enforce

Check None immediately

Avoid chaining calls on optional values

Prefer early returns

user = find_user(user_id)
if user is None:
    raise UserNotFoundError(user_id)

7. Comments Explain Why, Not What

Rule: If the code needs a “what” comment, rewrite the code.

# We retry because the external API is eventually consistent
retry_payment()


Reject

# Increment i by 1
i += 1

8. Errors & Exceptions

Rule: Be specific and intentional with exceptions.

Enforce

Custom exceptions for domain errors

Catch only what you can handle

Log context, not just messages

class PaymentFailedError(Exception):
    pass


Reject

Catching Exception

Swallowing stack traces

Using exceptions for normal control flow

9. Tests Are Required for Long-Lived Logic

Rule: If it’s important, it’s tested.

Enforce

Tests for:

Business logic

Edge cases

Failure paths

Prefer readable tests over clever ones

def test_withdraw_raises_when_amount_exceeds_balance():
    ...

10. Formatting & Consistency

Rule: Consistency beats preference.

Enforce

Black for formatting

isort for imports

flake8 / ruff for linting

No formatting discussions in reviews

Review stance: If the tool accepts it, so do we.

11. Refactoring Expectations

Rule: Leave the code better than you found it.

Encourage

Rename unclear variables while touching code

Extract small functions when logic grows

Add types when modifying existing code

Reject

“We’ll clean it up later” without a ticket

12. PR Review Checklist (Copy-Paste)

Reviewers should be able to answer yes to:

 Is the intent immediately clear?

 Are names descriptive and domain-driven?

 Are inputs validated and failures explicit?

 Are types complete and accurate?

 Would I be comfortable maintaining this in 2 years?

 Does this match existing patterns in the codebase?

If any answer is “no”, request changes.

Final Team Motto

Boring, explicit Python that fails loudly and ages gracefully.

Personal Coding Style
"I write explicit, readable, and defensive code optimized for teams and long-term maintenance. I value clarity over cleverness, fail fast on invalid states, and prefer boring solutions that age well.”