# Roadmap

The quarterly roadmap is maintained in the lab's private repository
(`hypneum-lab/library`, `roadmap/ROADMAP.md`) since 2026-11-15. It is an
operational planning document (hour budget, hosts, dated decisions,
incidents); scientific records stay in the study repositories.

What stays public here:

- the six programme principles, `docs/PROJECT-MANAGEMENT.md` §0 (the
  public source for "principle 3", "principle 6" cited by pre-registrations,
  ADRs and amendments);
- the hypothesis catalogue and its deltas, `docs/research/` (status of
  each claim, errata cited);
- the organisation profile, `profile/README.md`;
- the project-management rules, `docs/PROJECT-MANAGEMENT.md`.

Public versions of the file remain in the git history of this repository
and are not rewritten:

| Version | Commit | Date |
|---|---|---|
| v1 | `4aeb7fd` | 2026-10-25 |
| v2 | `8014889` | 2026-11-01 |
| v2.1 | `89eaec7` | 2026-11-06 |
| v2.2 | `12449ff` | 2026-11-11 (last public revision) |

```sh
git show 12449ff:docs/ROADMAP.md
```

Documents of this repository that cite `ROADMAP.md:<line>` refer to the
public version in force at their date (a few cite the `ROADMAP.md` of
`baby-brain` instead; the context says which).

## Reproducing a result across projects · 2026-12-27

Start from the study repository and record its revision, the protocol version and the unit of replication. A portability check answers whether the same inputs produce the same states on a second implementation. It cannot change a scientific verdict on its own.

For the Hopfield studies, use the [P1bis protocol](https://github.com/hypneum-lab/nerve-wml/tree/master/docs/prereg/hopfield-p1bis-ext) to identify the original endpoint. Keep exact stability, recovery from damaged cues and error-tolerant recall in separate columns. Report a hardware comparison only with a common timing boundary and an explicit meter domain. Document counterexamples, unavailable devices and fallback execution in the study record before updating the hypothesis catalogue.

## Reading guide · 2026-12-28

```mermaid
flowchart TD
    A["Research question"] --> B["Memory and replay"]
    A --> C["Communication and binding"]
    B --> D["Measure delayed retrieval"]
    C --> E["Intervene on message content"]
```

[Back to the README](../README.md) · [Logo (SVG)](assets/hypneum-logo.svg)
