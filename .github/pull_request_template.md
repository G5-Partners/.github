## Description

<!-- What was done and why. Focus on business context, not just the code.
     The reviewer doesn't share the same context as you — help them understand the motivation. -->


## Motivation / Context

<!-- Why is this change needed? What problem does it solve?
     If relevant, briefly explain the previous scenario vs. the new behavior. -->


## Related issue

<!-- Reference the issue using cross-repo syntax.
     This creates an automatic cross-link on GitHub. -->

Resolves org/repo#___

## Type of change

<!-- Select one. If multiple apply, pick the dominant one and mention the others in the description. -->

- [ ] Feature (new functionality)
- [ ] Bugfix (non-urgent fix)
- [ ] Hotfix (urgent production fix)
- [ ] Refactor (no behavior change)
- [ ] Documentation
- [ ] Infrastructure / CI
- [ ] Other: _________

## Impact scope

- [ ] This repository only
- [ ] Requires a complementary change in another repo
  - [ ] Companion PR: <!-- paste the PR link from the other repo -->

<!-- This section prevents partial merges that break functionality.
     If the task involves backend + frontend, both PRs must be linked here. -->

## Database changes

<!-- Skip this section if the PR doesn't touch the database. -->

- [ ] Migration script included
- [ ] Schema change is backwards compatible
- [ ] Affects production data (requires extra attention on deploy)
- [ ] Foreign keys / constraints reviewed across environments

<!-- Mention any data migration steps, manual interventions required,
     or order-of-deploy considerations. -->


## Risk & Rollback

<!-- What happens if this breaks in production? -->

**Risk level:** Low / Medium / High

**Rollback plan:**
<!-- Can this be reverted with a simple `git revert`?
     Does it require reverting a migration, restoring data, or changing a config?
     If a hotfix, describe how to disable the change quickly (feature flag, config toggle, etc.). -->


## How to test

<!-- Objective steps for the reviewer to validate the change.
     Be specific: which endpoint to call, which screen to access, what data to use.
     Don't just write "run the tests" — detail the scenario. -->

1.
2.
3.

## Screenshots / Evidence

<!-- If applicable: prints, GIFs, logs or terminal output.
     For visual changes (frontend), screenshots are mandatory. -->


## Author checklist

- [ ] I performed a self-review of my own code before requesting review
- [ ] Code follows the project's standards
- [ ] Tests have been added or updated
- [ ] Breaking changes are documented (or N/A)
- [ ] Commit messages follow the `[Prefix] Description` standard
- [ ] Branch named according to standard (`type/id-description`)
- [ ] Documentation updated (if necessary)
- [ ] GitHub Projects issue moved to "In Review"

## Notes for the reviewer

<!-- Points of attention, conscious trade-offs, open questions,
     or technical debt left for later.
     Indicate where the reviewer should start reading, if there's
     a main file or method. -->
