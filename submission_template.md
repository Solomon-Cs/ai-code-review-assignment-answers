# AI Code Review Assignment (Python)

## Candidate

- Name: Solomon Shiferaw
- Approximate time spent: 1 hours

---

# Task 1 — Average Order Value

## 1) Code Review Findings

### Critical bugs

- The function divides by the total number of orders (len(orders)) instead of the number of non-cancelled orders, producing an incorrect average.
- A division-by-zero error occurs if all orders are cancelled or the input list is empty.

### Edge cases & risks

- Orders missing the "status" or "amount" keys raise KeyError.
- Non-numeric "amount" values cause runtime errors.
- Negative or zero values are not validated or document

### Code quality / design issues

- No defensive programming or input validation.
- Logic in the loop and denominator are inconsistent.
- No documentation or explanation of edge case behavior.

## 2) Proposed Fixes / Improvements

### Summary of changes

- Track the count of valid (non-cancelled) orders explicitly.
- Safely access dictionary keys using .get().
- Validate numeric amounts.
- Return 0 when no valid orders exist to avoid division by zero.

### Corrected code

See `correct_task1.py`

> Note: The original AI-generated code is preserved in `task1.py`.

### Testing Considerations

If you were to test this function, what areas or scenarios would you focus on, and why?
I focus on:

- Mixed cancelled and non-cancelled orders
- All orders cancelled
- Empty order list
- Orders with missing or invalid fields
- Very large order amounts
  Because These cases ensure correctness, stability, and robustness.

## 3) Explanation Review & Rewrite

### AI-generated explanation (original)

> This function calculates average order value by summing the amounts of all non-cancelled orders and dividing by the number of orders. It correctly excludes cancelled orders from the calculation.

### Issues in original explanation

- Incorrectly states that cancelled orders are excluded from the denominator.
- Does not mention division-by-zero risk.
- Omits behavior for invalid or missing data.

### Rewritten explanation

- This function calculates the average value of non-cancelled orders by summing their numeric amounts and dividing by the count of valid orders. Cancelled orders are excluded from both the sum and the denominator. If no valid orders are present, the function safely returns 0 to avoid division by zero.

## 4) Final Judgment

- Decision: Approve
- Justification: The corrected implementation fixes a critical logical error, prevents division by zero, and adds safe handling for invalid input while keeping the function simple and readable.
- Confidence & unknowns: High confidence. Assumes returning 0 is acceptable when no valid orders exist.

---

# Task 2 — Count Valid Emails

## 1) Code Review Findings

### Critical bugs

- The function treats any string containing "@" as a valid email, which is incorrect.
- Non-string inputs (e.g., None, integers) cause a TypeError.

### Edge cases & risks

- Strings like "@", "user@", or "@domain" are incorrectly counted as valid.
- No explicit handling of malformed inputs.

### Code quality / design issues

- Validation logic is overly simplistic.
- No documentation of what “valid” means.

## 2) Proposed Fixes / Improvements

### Summary of changes

- Ensure values are strings before validation.
- Use a simple regular expression for basic email validation.
- Maintain minimal complexity while improving correctness.

### Corrected code

See `correct_task2.py`

> Note: The original AI-generated code is preserved in `task2.py`.

### Testing Considerations

If you were to test this function, what areas or scenarios would you focus on, and why?
I focus on:

- Valid and invalid email formats
- Non-string values
- Empty lists
- Lists with mixed valid and invalid entries
  Because These ensure correctness and type safety.

## 3) Explanation Review & Rewrite

### AI-generated explanation (original)

> This function counts the number of valid email addresses in the input list. It safely ignores invalid entries and handles empty input correctly.

### Issues in original explanation

- Overstates correctness of email validation.
- Does not mention limitations or validation logic.
- Claims safety that the original code does not provide.

### Rewritten explanation

- This function counts the number of valid email addresses in a list by ensuring each value is a string and matches a basic email format pattern. Invalid formats and non-string values are ignored. The function safely handles empty input lists.

## 4) Final Judgment

- Decision: Approve
- Justification: The revised approach significantly improves correctness and safety while maintaining minimal complexity.
- Confidence & unknowns: High confidence. The email validation is intentionally basic and not fully RFC-compliant.

---

# Task 3 — Aggregate Valid Measurements

## 1) Code Review Findings

### Critical bugs

- The function divides by len(values) even though None values are excluded from the sum.
- Division-by-zero occurs when all values are None.
- float(v) may raise exceptions for invalid inputs.

### Edge cases & risks

- Mixed types (strings, objects) cause runtime errors.
- Empty lists and all-invalid lists are not handled safely.

### Code quality / design issues

- Inconsistent counting logic.
- No error handling or documentation.

## 2) Proposed Fixes / Improvements

### Summary of changes

- Track the count of valid numeric values explicitly.
- Wrap numeric conversion in try/except.
- Return 0 when no valid measurements exist.

### Corrected code

See `correct_task3.py`

> Note: The original AI-generated code is preserved in `task3.py`.

### Testing Considerations

If you were to test this function, what areas or scenarios would you focus on, and why?

## 3) Explanation Review & Rewrite

### AI-generated explanation (original)

> This function calculates the average of valid measurements by ignoring missing values (None) and averaging the remaining values. It safely handles mixed input types and ensures an accurate average

### Issues in original explanation

- Claims safety that does not exist in the original implementation.
- Does not mention division-by-zero behavior.
- Ignores invalid non-numeric inputs.

### Rewritten explanation

- This function computes the average of valid numeric measurements by ignoring None and non-numeric values. Only successfully converted numeric values are included in both the sum and the count. If no valid measurements exist, the function returns 0 to prevent division by zero.

## 4) Final Judgment

- Decision: Approve
- Justification: The fixes resolve critical mathematical and runtime errors and ensure accurate results with minimal additional complexity.
- Confidence & unknowns: High confidence. Assumes returning 0 is acceptable when no valid measurements are present.
