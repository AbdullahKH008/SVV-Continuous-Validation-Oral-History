# Task 1 — Software Quality Validation Criteria

Measurable criteria the CI pipeline must check on every change to the Digital Oral History Archive.

| Quality attribute | Validation criterion — What software function or behavior should be checked? | Expected result — What should happen if it works correctly? |
|---|---|---|
| Functional correctness | The system must check that an interviewee's publication permission is recorded before an interview can be published. | 100% of publish attempts without recorded permission are blocked, and the interview stays unpublished. |
| Reliability | Existing features must still work after a code change — the full regression suite must run on every change. | 0 failures in the regression suite; no previously working feature breaks. |
| Performance | Searching the archive must stay fast as the number of interviews grows. | A search across 10,000 interviews returns results within 3 seconds. |
| Security | Private interviews must never appear in public search results. | 0 private interviews appear in any public search result. |
| Maintainability | Every code change must pass static code checks and have automated tests covering it. | 0 critical static-analysis issues, and at least 80% test coverage on the changed code. |
| Usability | An incomplete interview record must be rejected at entry, with a message naming the missing field, and the data already entered must not be lost. | 100% of incomplete submissions are rejected with the missing field named, and the entered data is kept for correction. |
