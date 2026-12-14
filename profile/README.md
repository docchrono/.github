# DocChrono

Build a chronology from English documents and check each claim against the passage it came from. DocChrono is a local-first Python toolkit for reviewing what a set of sources says.

Start with the [core library and CLI](https://github.com/docchrono/docchrono).
To try the proposed browser workflow, follow the [fictional contract review](https://github.com/docchrono/docchrono/tree/812a11a1af706e93a26dce20275fe2f4ee8f7107/examples/contract-review).
Compare two accounts of approval, correct a deposit and add a missed settlement.
This requires the development checkout in [PR #9](https://github.com/docchrono/docchrono/pull/9).

To try the proposed workflow in a fresh directory, use the GitHub CLI.

```sh
gh repo clone docchrono/docchrono
cd docchrono
gh pr checkout 9
```

Then follow the [setup instructions](https://github.com/docchrono/docchrono/blob/812a11a1af706e93a26dce20275fe2f4ee8f7107/docs/getting-started.md).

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

[Try one focused test](https://github.com/docchrono/docchrono/blob/812a11a1af706e93a26dce20275fe2f4ee8f7107/docs/contributing/first-contribution.md),
[inspect the extraction results](https://github.com/docchrono/docchrono/tree/812a11a1af706e93a26dce20275fe2f4ee8f7107/benchmarks/reports)
or [test a review without live help](https://github.com/docchrono/docchrono/blob/812a11a1af706e93a26dce20275fe2f4ee8f7107/docs/pilot.md).
These guides accompany the development checkout. The maintainer aims to triage weekly.

[Find a scoped task](https://github.com/docchrono/docchrono/issues?q=is%3Aissue+is%3Aopen+label%3Aready) or [discuss a use case](https://github.com/docchrono/docchrono/discussions). A synthetic passage that exposes a missed date is a useful contribution. Keep confidential files out of public issues. [Report vulnerabilities privately](https://github.com/docchrono/docchrono/security/advisories/new).
