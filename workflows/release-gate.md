No Pull Request may be created until all gates pass.

Gate 1: Correctness

* Requirements satisfied
* Bug reproduced before fix
* Bug no longer reproducible

Gate 2: Unit Testing

* Existing tests pass
* New tests added
* Edge cases tested

Gate 3: Integration Testing

* Related components verified
* No broken workflows

Gate 4: Regression Testing

* Verify neighboring functionality

Gate 5: Performance

* No significant slowdown
* No unnecessary queries
* No memory regressions

Gate 6: Security

* Input validation
* Authorization
* Data exposure review

Gate 7: Maintainability

* Follows project patterns
* No code duplication
* Readability acceptable

Gate 8: Architecture

* Solution aligns with repository design

Gate 9: Learning Capture

* Lessons extracted
* Patterns recorded

Only after all gates pass may a PR be generated.
