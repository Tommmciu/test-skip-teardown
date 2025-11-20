# Test Skip Teardown Action

This repo tests the skip teardown detection logic.

## How to Test

### Test Case 1: PR Title with Flag
1. Create a branch: `git checkout -b test-skip-title`
2. Make a change: `echo "test" >> test.txt`
3. Commit: `git commit -am "test commit"`
4. Push: `git push -u origin test-skip-title`
5. Create PR with title: `feat: test feature [skip teardown]`
6. ✅ Expected: Workflow shows "Skipping teardown"

### Test Case 2: Commit Message with Flag
1. Create a branch: `git checkout -b test-skip-commit`
2. Make a change: `echo "test2" >> test.txt`
3. Commit: `git commit -am "test commit [skip-teardown]"`
4. Push and create PR with normal title
5. ✅ Expected: Workflow shows "Skipping teardown"

### Test Case 3: No Flag (Normal)
1. Create a branch: `git checkout -b test-normal`
2. Make a change: `echo "test3" >> test.txt`
3. Commit: `git commit -am "test commit"`
4. Push and create PR with normal title
5. ✅ Expected: Workflow shows "Running teardown"

### Test Case 4: Synchronize Event
1. Open a PR without skip flag
2. Add new commit with: `git commit -am "another change [skip teardown]"`
3. Push to trigger synchronize event
4. ✅ Expected: Workflow detects skip flag in new commit

## Skip Flag Variants
Both formats work (case-insensitive):
- `[skip teardown]`
- `[skip-teardown]`
- `[SKIP TEARDOWN]`

## Action Details

The `check-skip-teardown` action checks for the skip flag in:
- **PR Title**: Checks the title of the pull request
- **PR Description**: Checks the body/description of the pull request
- **Commit Messages**:
  - For initial PR events (opened, reopened): checks all commits in the PR
  - For synchronize events: only checks new commits since the last build

This approach ensures that developers can skip teardown by adding the flag in any convenient location, and for PR updates, only the new commits are scanned to improve performance.
