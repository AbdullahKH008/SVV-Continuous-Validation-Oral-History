# Task 3 — Continuous Validation Evidence

Evidence generated and preserved whenever the CI pipeline executes.

| Evidence | Information to be recorded |
|---|---|
| Validation test results | Number of tests passed and failed, taken from the test runner output, for example 123 passed and 1 failed. |
| Quality check outcomes | Which quality criteria from Task 1 were satisfied and which were not, taken from the pipeline quality gate. |
| Failed validation conditions | Details of each unsuccessful validation check: the test name, the expected result, the actual result, and a link to the log. |
| Software version | The Git commit identifier of the code that was tested, the full commit hash and the branch name. |
| Pipeline execution status | Successful or failed, taken from the CI pipeline run, with the date and time it ran. |
| Validation report | An overall validation summary: total tests, pass and fail counts, criteria met, any failures, and links to the full test log and report. |
