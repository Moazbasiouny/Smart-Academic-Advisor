# Test Cases

## Test Case 1: Student Eligibility
- Input: Student completed Programming_I.
- Expected Result: Student is eligible for Programming_II.
- Actual Result: Ahmed and Sara were inferred as eligible.
- Status: Passed.

## Test Case 2: Changing Input Facts
- Input: Remove Sara's hasCompletedCourse relationship with Programming_I.
- Expected Result: Sara is no longer eligible for Programming_II.
- Actual Result: The inferred eligibility disappeared.
- Status: Passed.

## Test Case 3: Restoring Input Facts
- Input: Restore Sara's completed course relationship.
- Expected Result: Sara becomes eligible again.
- Actual Result: The inferred eligibility returned.
- Status: Passed.
