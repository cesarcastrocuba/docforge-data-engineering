# DocForge data engineering examples

Worked data engineering cases from the *Data Engineering Handbook*, each with the documents a data
team writes for it, built with [DocForge](https://github.com/cesarcastrocuba/docforge) and its
architecture and security packs.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the other case sites of the library, so the documents of one case are the
context of the next. Dates agree with the
[data governance](https://github.com/cesarcastrocuba/docforge-data-governance) and
[data architecture](https://github.com/cesarcastrocuba/docforge-data-architecture) examples: the
lakehouse goes live on 17 January 2028, Hadoop is switched off on 30 September 2028 and the old
warehouse on 31 October 2028.

The library has a case site for each of its twelve handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and data engineering (this site).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

| Case | The question | Documents |
| --- | --- | --- |
| [The cent that came back](cases/store-sales-pipeline/case.md) | How does a sale keep its value from the till to the fourteenth consumer? | Decision record, migration plan, interface specification |
| [Nothing failed, everything was late](cases/night-batch/case.md) | How do you move work that nobody fully knows, without moving its failures with it? | Migration plan, postmortem, technical debt register |
| [Every value check passed](cases/price-pipeline/case.md) | How do you test data whose faults you cannot list in advance? | Postmortem, quality scenarios, readiness review |
| [Bananas with the targets of a garden hose](cases/keys-and-definitions/case.md) | Who else depends on what we change? | Data architecture, decision record, migration plan |
| [A restore is a time machine](cases/erase-rotate-restore/case.md) | How do you prove that something is gone, that a key change breaks nothing, and that a backup comes back? | Low-level design, exercise plan, migration plan |
| [An index that remembers what was withdrawn](cases/procedures-index/case.md) | How does an index stay fresh, permissioned and right about what no longer applies? | Data architecture, technology evaluation, migration plan |

Each case folder holds the brief (`case.md`), the figures it assumes (`assumptions.yaml`) and one
folder per document. Facts come from the handbook's worked examples and are cited to their section;
everything the handbook does not give is marked as assumed.

## Build

```bash
make check     # build every document of every case
make site      # build the whole site and check it
```

The DocForge version is pinned in `docforge.lock` and in the workflows, which also run
`docforge site coverage .` and the shared hygiene checks. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the rules of a new case.

## Licence

Content is licensed under [CC BY-SA 4.0](LICENSE); code under [MIT](LICENSE-CODE). See
[NOTICE.md](NOTICE.md).
