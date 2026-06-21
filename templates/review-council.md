Before every PR run:

Engineer
↓
Reviewer
↓
QA
↓
Red Team
↓
Architect
↓
Career Agent

Each agent must sign off.

Example:

Engineer: PASS
Reviewer: PASS
QA: FAIL
Reason: Missing empty-state test
Red Team: FAIL
Reason: Race condition
Architect: PASS
Career: PASS

PR blocked if any FAIL.

"Break My Fix" Phase:
After implementation, prompt Red Team:
Assume this fix is wrong.
How would you break it?
Generate 20 realistic failure scenarios.
Try to invalidate the implementation.

Confidence Assessment:
Force every implementation to produce:

Confidence Assessment
Correctness: 90%
Test Coverage: 85%
Regression Risk: 20%
Security Risk: 10%
Performance Risk: 5%

Overall Confidence: 87%

Anything below Overall Confidence < 80% cannot generate a PR. Return to implementation.
