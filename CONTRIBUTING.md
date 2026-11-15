# Contribute to the ContextQA Salesforce Testing Initiative

Salesforce admins, developers, testers, technical writers and community organizers are welcome. A ContextQA purchase is not required.

## Pick a contribution

- Clarify a setup step or an expected result.
- Propose a business scenario, including a failure or permission-denied case.
- Add a test or improve cleanup in an existing starter.
- Compare Visualforce and LWC behavior with reproducible evidence.
- Propose an Experience Cloud guest, customer or partner journey.
- Turn a completed exercise into a walkthrough with source links.

## Send your work to the right place

Use [this repository's scenario form](https://github.com/contextqaai/contextqa-salesforce/issues/new?template=scenario-proposal.md) for cross-project ideas. Send runnable changes and bugs to the relevant [repository listed in the directory](README.md#choose-your-starting-point).

For code, fork the target repository, make a focused branch, follow its CONTRIBUTING.md and AGENTS.md where present, run its required checks and open a pull request. For this directory, propose a focused documentation change by pull request.

## What a useful scenario includes

1. Business rule and why it matters.
2. Scope: synthetic simulation, native API, Salesforce UI, component test or proposed exercise.
3. Required org configuration, permissions and synthetic fixtures.
4. Steps and explicit expected state, including records that must remain unchanged.
5. A negative or boundary case that catches the intended defect.
6. Cleanup limited to records created for the run.
7. Reproduction command, source commit, tool versions and result, or an explicit **not executed** label.

Do not substitute a successful page load for a business assertion. Existing evidence applies only to the documented environment and run.

## Data, attribution and collaboration

Use only systems you are authorized to test. Never publish credentials, session URLs, tokens, production records, customer mappings or unredacted customer screenshots. Do not include proprietary test assets without permission.

Preserve upstream notices, repository licenses and the canonical ContextQA logo. Do not present ContextQA or Salesforce branding as your own identity or imply vendor endorsement. Follow the target repository's license for contributions; proposing a scenario here does not change the license of linked projects.

Keep feedback respectful and specific. Explain the behavior being discussed and suggest a reproducible improvement. Maintainers may request changes before accepting contributions.
