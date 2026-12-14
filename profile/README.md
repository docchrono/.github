# DocChrono

Build a chronology from English documents and check each claim against the passage it came from. DocChrono is a local-first Python toolkit for reviewing what a set of sources says.

Start with the [core library and CLI](https://github.com/docchrono/docchrono).
To try the proposed browser workflow, follow the [fictional contract review](https://github.com/docchrono/docchrono/tree/398a8dc1a72c0c070c3b9a7a711842b66589b58c/examples/contract-review).
Compare two accounts of approval, correct a deposit and add a missed settlement.
This requires the development checkout in [PR #9](https://github.com/docchrono/docchrono/pull/9).

To try the proposed workflow in a fresh directory, use the GitHub CLI.

```sh
gh repo clone docchrono/docchrono
cd docchrono
gh pr checkout 9
```

Then follow the [setup instructions](https://github.com/docchrono/docchrono/blob/398a8dc1a72c0c070c3b9a7a711842b66589b58c/docs/getting-started.md).

## Examples

These examples use [DocChrono 0.1.0](https://pypi.org/project/docchrono/0.1.0/). Functionality is alpha. Check source passages yourself. A shared name can refer to different people, and an email header alone cannot establish receipt.

| Question | Example |
| --- | --- |
| Who approved the contract, and which records mention payment? | [Contract evidence](https://github.com/docchrono/docchrono-contract-evidence-graph) |
| How do I save and inspect a case in a terminal? | [CLI case file](https://github.com/docchrono/docchrono-cli-casefile) |
| How do I trace a denial back to the original words? | [Compliance claims](https://github.com/docchrono/docchrono-compliance-claims) |
| Which reports describe an incident? | [Incident timeline](https://github.com/docchrono/docchrono-incident-timeline) |
| Where does a dated entry appear on a PDF page? | [Research archive](https://github.com/docchrono/docchrono-research-archive) |
| How do I export a review queue from a Windows workflow? | [UiPath integration](https://github.com/docchrono/docchrono-uipath-examples) |

## Contribute

- **Developers** can [try one focused test](https://github.com/docchrono/docchrono/blob/398a8dc1a72c0c070c3b9a7a711842b66589b58c/docs/contributing/first-contribution.md) and [choose an open task](https://github.com/docchrono/docchrono/issues?q=is%3Aissue+is%3Aopen+label%3Aready).
- **Readers** can [annotate eight short passages](https://github.com/docchrono/docchrono/issues/15). Record an independent reading before opening the [benchmark results](https://github.com/docchrono/docchrono/tree/398a8dc1a72c0c070c3b9a7a711842b66589b58c/benchmarks/reports).
- **Reviewers** can [try the contract pilot](https://github.com/docchrono/docchrono/issues/16) and ask a second reader to check the exported chronology. Use the fictional inputs and record where you needed help.

The maintainer aims to triage weekly. [Discuss a use case](https://github.com/docchrono/docchrono/discussions) or share a synthetic passage that exposes a missed date. Keep confidential files out of public issues. [Report vulnerabilities privately](https://github.com/docchrono/docchrono/security/advisories/new).
