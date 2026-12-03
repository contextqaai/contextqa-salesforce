<a href="https://contextqa.com/?utm_source=github&utm_medium=community&utm_campaign=salesforce_testing_initiative&utm_content=initiative_logo"><img src="https://raw.githubusercontent.com/contextqaai/salesforce-playwright-starter/main/demo/contextqa-logo.svg" alt="ContextQA" width="200"></a>

# ContextQA Salesforce Testing Initiative

A community initiative by [ContextQA](https://contextqa.com/) for Salesforce admins, developers, QA engineers and community leaders to share reproducible testing examples, improve regression coverage and learn together.

**[Explore Salesforce testing with ContextQA](https://contextqa.com/solutions/salesforce-testing/?utm_source=github&utm_medium=community&utm_campaign=salesforce_testing_initiative&utm_content=initiative_solution)** · **[Contribute a scenario](CONTRIBUTING.md)** · **[Invite your community](COMMUNITY.md)**

## Preparing for a release?

**[Book a Salesforce Release Readiness Review](https://contextqa.com/salesforce-release-testing/)** for one business process in your sandbox: an impact review, UI/API tests and evidence your team can keep. This is separate from the free community examples.

For a self-guided start, use the [seasonal readiness guide](https://learning.contextqa.com/packaged-application-testing/salesforce-testing/seasonal-release-readiness) and the [SX360 community evidence register](https://github.com/contextqa-salesforce/sx360). The register organizes reviewed changes, owners and evidence gaps; it does not scan your org or execute tests.

## Choose your starting point

| Resource | What you can work on | Environment and evidence |
| --- | --- | --- |
| [Playwright starter](https://github.com/contextqaai/salesforce-playwright-starter) | Lead conversion, case closure, permissions and routing examples | 12 browser scenarios against a local synthetic application; no Salesforce account needed |
| [Selenium starter](https://github.com/contextqaai/salesforce-selenium-starter) | The same business scenarios with Selenium | Same 12 scenarios, not 12 additional unique scenarios; local synthetic application |
| [Lightning / LWC lab](https://github.com/contextqaai/testing-lab-salesforce-lwc/blob/main/lab/README.md) | Salesforce sample-app testing exercises | Requires your own approved Salesforce org; ContextQA execution results are not verified |
| [Visualforce to LWC lab](https://github.com/contextqaai/testing-lab-salesforce-visualforce/blob/main/lab/README.md) | Migration and behavior-parity exercises | Requires your own approved Salesforce org; ContextQA execution results are not verified |
| [Full ContextQA Testing Lab](https://github.com/contextqaai/testing-lab) | Explore other application stacks and testing exercises | See each track for setup and execution status |

Both starters also document an opt-in native API companion with three checks previously verified in one approved test org. Read their setup and evidence limitations before use. The default browser suites do not execute Salesforce UI or Flow Builder.

This repository is the initiative directory and contribution guide; it does not contain an executable test suite.

## Join and contribute

1. Choose a repository above and follow its setup guide.
2. Pick one business rule: describe the role, test data, action and expected result.
3. [Propose a scenario](https://github.com/contextqaai/contextqa-salesforce/issues/new?template=scenario-proposal.md), improve a walkthrough, or submit a pull request to the relevant repository.
4. Include a negative case, cleanup instructions and reproducible evidence when available. Label proposals and unexecuted examples clearly.

You can contribute without buying ContextQA. First contributions can be documentation corrections, clearer assertions, accessibility checks or an anonymized scenario proposal. Follow the [contribution guide](CONTRIBUTING.md) and the target repository's license and contribution requirements.

## Help shape the next examples

We welcome proposals for permission boundaries, lead conversion, case lifecycle, LWC interactions, Visualforce migration, and Experience Cloud customer or partner journeys. These are contribution topics, not a claim of implemented or verified coverage.

For Experience Cloud proposals, distinguish guest, customer and partner access; describe record visibility, expected denials and cleanup. Use synthetic records and an authorized non-production environment.

## Bring this to your Salesforce community

Run a study session, review one scenario together, or contribute a missing assertion. [Use the invitation and workshop outline](COMMUNITY.md) for Salesforce admin/developer groups, Trailblazer groups and QA communities where resource sharing is permitted.

## ContextQA and further help

[ContextQA](https://contextqa.com/) builds test automation software. This initiative connects learning resources and community contributions with practical Salesforce testing needs.

[Learn about ContextQA Salesforce testing](https://contextqa.com/solutions/salesforce-testing/?utm_source=github&utm_medium=community&utm_campaign=salesforce_testing_initiative&utm_content=initiative_learn) · [Discuss your Salesforce workflow](https://contextqa.com/book-a-demo/?utm_source=github&utm_medium=community&utm_campaign=salesforce_testing_initiative&utm_content=initiative_demo)

The source examples and commercial ContextQA platform have separate setup and support requirements. A contribution does not require a demo booking.

## Reference this initiative

Suggested reference: **ContextQA Salesforce Testing Initiative — community testing examples and contribution resources.**

Link to [this initiative](https://github.com/contextqaai/contextqa-salesforce) when referencing the collection, and [ContextQA](https://contextqa.com/) when naming the organization behind it. For a technical example, also cite its source repository and commit. Attribution must retain the relevant upstream licenses and credits.

This is an independent ContextQA initiative, not an official Salesforce program or an endorsement by Salesforce or the upstream sample authors. Existing repositories retain their own licenses; this directory does not relicense them.
