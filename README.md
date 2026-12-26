<p align="center"><img src="images/hero.svg" alt="KARA" width="720"></p>

# KARA: samples

<p align="center"><b>The KARA samples lane: 2 of 5 Harbor task bundles.</b></p>

<p align="center"><a href="#task-overview"><img src="https://img.shields.io/badge/bundles-2_of_5-845EF7" alt="bundles: 2 of 5"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/sealed-0-845EF7" alt="sealed: 0"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/measured-0_of_2-845EF7" alt="measured: 0 of 2"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/grandfathered--advisory-2-845EF7" alt="grandfathered-advisory: 2"></a></p>

<p align="center"><sub><a href="#research-paper">Research paper</a> | <a href="#research-problem-statement">Research problem statement</a> | <a href="#research-experimentation-design">Research experimentation design</a> | <a href="#task-overview">Task overview</a> | <a href="#harbor-format-walkthrough">Harbor format walkthrough</a> | <a href="#contact">Contact</a></sub></p>

## Research paper

_Not yet written._

## Research problem statement

_Not yet written._

## Research experimentation design

_Not yet written._

## Task overview

The public sample of this corpus: at most 5 Harbor task bundles, anchors first, then in seal order.

Each bundle is one Harbor task in a directory named by its content-derived uuid5, so the name doubles as an integrity check. This page is rendered from the resident bundles on every reconcile; a value a bundle does not carry reads `absent`, and the page never fills one in.

| Property | Value |
| --- | --- |
| Bundles | 2 of 5 |
| Sealed | 0 of 2 |
| Registrations | unregistered (2) |
| Audit verdicts | none (2) |
| Harbor schema | 1.3 (1), absent (1) |

Pass rates are measured by the trials recorded in each bundle, not by a signed pilot, and no tier is claimed.

| Bundle | Model | Trials | Successes | pass@1 | pass@5 |
| --- | --- | --- | --- | --- | --- |
| 21b44ef3-9bf0-5ac9-92ea-053f42aeef96 | not yet measured | - | - | - | - |
| c456c486-f4f9-5c5c-b2cd-8a0f127e7462 | not yet measured | - | - | - | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
xychart-beta
    x-axis ["arithmetic", "bounded-continuous", "machine-learning", "optimization", "rl", "transformer"]
    y-axis 0 --> 1
    bar [1, 1, 1, 1, 1, 1]
```

The verdict is the audit outcome recorded at the sealed digest, and `none` means no verdict has landed for that digest yet. Only an authoring run removes a bundle from this lane, so removal waits for the next one.

| uuid | Verdict | Sealed digest | Stream |
| --- | --- | --- | --- |
| 21b44ef3-9bf0-5ac9-92ea-053f42aeef96 | none | absent | none |
| c456c486-f4f9-5c5c-b2cd-8a0f127e7462 | none | absent | none |

| Keyword | Bundles |
| --- | --- |
| arithmetic | 1 |
| bounded-continuous | 1 |
| machine-learning | 1 |
| optimization | 1 |
| rl | 1 |
| transformer | 1 |

| Bundle | Task | Keywords | Registration | Sealed at |
| --- | --- | --- | --- | --- |
| [`21b44ef3-9bf0-5ac9-92ea-053f42aeef96`](21b44ef3-9bf0-5ac9-92ea-053f42aeef96/) | `arith/add2-8d-trained` | arithmetic, bounded-continuous, machine-learning, optimization, rl, transformer | unregistered | unsealed |
| [`c456c486-f4f9-5c5c-b2cd-8a0f127e7462`](c456c486-f4f9-5c5c-b2cd-8a0f127e7462/) | absent | absent | unregistered | unsealed |

## Harbor format walkthrough

| Entry | Role |
| --- | --- |
| `task.toml` | runner manifest |
| `instruction.md` | objective the agent reads |
| `environment/` | agent sandbox image |
| `tests/` | verifier, hidden from the agent |
| `solution/` | private oracle |
| `README.md` | - |
| `dataset/` | - |
| `inspector.html` | - |
| `iterations.json` | - |
| `trajectories/` | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
flowchart LR
    bundle["&lt;uuid&gt;/"]
    bundle --> n0["task.toml<br/>runner manifest"]
    bundle --> n1["instruction.md<br/>objective the agent reads"]
    bundle --> n2["environment/<br/>agent sandbox image"]
    bundle --> n3["tests/<br/>verifier, hidden from the agent"]
    bundle --> n4["solution/<br/>private oracle"]
    bundle --> n5["README.md"]
    bundle --> n6["dataset/"]
    bundle --> n7["inspector.html"]
    bundle --> n8["iterations.json"]
    bundle --> n9["trajectories/"]
```

1. `task.toml` declares the schema, the metadata, the agent, and the environment.
2. `instruction.md` is what the agent reads.
3. `environment/` builds the sandbox the agent works in.
4. `tests/` grades the result.
5. `solution/` is the private oracle.
6. Run one bundle with Harbor against its directory: `harbor run -p <bundle> -a <agent> -e docker`.

Each bundle directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, and `tests/` the verifier. Point a Harbor runner at one bundle directory to reproduce it; `solution/` stays private.

## Contact

[research@ethara.ai](mailto:research@ethara.ai)

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
