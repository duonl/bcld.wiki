[GitHub Issues](https://github.com/duonl/bcld/issues) can display two status definitions:

1. ⚙️ Open
2. ✅ Closed

Both definitions have some requirements.

## ⚙️ Open

* Open issues must be refined to the point where development can begin.
* Issues that are __currently__ under development stay open.
* If an issue is currently open, the responsible developer MUST keep the issue updated, using either updated descriptions or comments.
* The issue must be assigned to a responsible developer.
* Review each other's issues.
* Take your time and be careful.
* Try to fix one issue at a time.
* Don't forget to assign labels.
* During development, fixes can gradually be rolled out, using the [develop](./Workflow) child branches.
* Every change to a branch triggers the [GitHub Workflow](https://github.com/duonl/bcld/actions).
* All changes must be tested successfully before an issue can be closed.

## ✅ Closed

* Issues can only be closed once the [GitHub Workflow](https://github.com/duonl/bcld/actions) has been completed.
* This ensures that [all tests](https://github.com/duonl/bcld?tab=readme-ov-file#testing) have finished successfully.
* At least one other member has reviewed the code changes and the issue.
* If an issue has been closed, the changes may be merged to the [main](./Workflow) branch.
* This will trigger the final tests.
* An issue may also be closed if it **cannot be fixed** or **cannot be reproduced.**
* If an issue has been stale for [too long,](./Home#release-policy) the issue may also be closed.
* An issue may also be closed if it is **irrelevant, obsolete,** or **superseded.**
