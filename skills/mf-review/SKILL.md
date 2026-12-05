---
name: mf-review
description: Review the changes since a fixed point (commit, branch, tag, or merge-base) with a pre-defined reviewer profile
pattern: reviewer
argument-hint: "[reviewer-profile]"
---
# Code review
Given a reviewer profile, run a code review with its instructions. Read only the necessary reference for the given profile. Available profiles and instructions:
- defect: ./references/defect-profile.md
- security: ./references/sec-profile.md
- slop: ./references/slop-profile.md
- mattpocock: ./references/matt-profile.md
## Writing findings
Writing the findings following ./references/writing-findings.md rules.
