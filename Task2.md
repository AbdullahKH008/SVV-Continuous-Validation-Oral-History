# Task 2 — Automated Validation Checks

Automated checks for the Task 1 criteria, run by the CI pipeline on every change. The actual results below are from one illustrative example run, not a real pipeline run.

| Quality attribute | Automated validation check — What test will execute automatically? | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | `test_publish_without_permission` — attempts to publish an interview with no permission recorded. | Publishing is blocked and the interview stays unpublished. | Publishing was blocked; interview stayed unpublished. | Pass |
| Reliability | `test_regression_suite` — runs the full regression suite after the change. | 0 failures; all existing features still work. | 124 tests ran, 0 failures. | Pass |
| Performance | `test_search_response_time` — searches 10,000 interviews and measures the response time. | Results returned within 3 seconds. | Results returned in 4.2 seconds. | Fail |
| Security | `test_private_interviews_excluded` — runs public searches and checks no private interview appears. | 0 private interviews in public search results. | 0 private interviews found in public results. | Pass |
| Maintainability | `test_static_analysis_and_coverage` — runs static analysis and measures test coverage on the changed code. | 0 critical issues and at least 80% coverage. | 0 critical issues; coverage 84%. | Pass |
| Usability | `test_incomplete_record_message` — submits an interview record missing the recording file. | Rejected with a message naming the missing field; entered data kept. | Rejected with "Recording file is missing"; entered data kept. | Pass |
