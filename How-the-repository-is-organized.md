The repository is a fork of [`autowarefoundation/autoware`](https://github.com/autowarefoundation/autoware). Most of
it is upstream content, left as it is. The fork's own work is in a few places.

## What the fork adds

| Path | What it holds |
|---|---|
| [`assurance/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md) | Every assurance work product, the decision register, the safety case records, and the tools that check and generate them |
| [`CLAUDE.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/CLAUDE.md) | The working rules for the AI assistant that drafts much of the work, including the checks to run before pushing |
| [`.github/workflows/assurance.yaml`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/.github/workflows/assurance.yaml) | CI for `assurance/`: the decision register, the case records, headers, links, tables, every generator with `--check`, the unit tests |
| [`wiki/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/wiki/README.md), [`tools/wiki/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/tools/wiki/build_wiki.py), [`.github/workflows/wiki.yaml`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/.github/workflows/wiki.yaml) | This wiki: its pages, the tool that builds them, and the workflow that checks and publishes them |

## What comes from upstream

| Path | What it holds |
|---|---|
| [`repositories/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/repositories/autoware.repos) | The `.repos` files that pin each Autoware source repository to a version. `autoware.repos` is the one the assurance work refers to |
| [`ansible/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/tree/main/ansible), [`docker/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/tree/main/docker) | Upstream tooling to set up a machine and build Autoware |
| [`LICENSE`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/LICENSE), [`NOTICE`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/NOTICE), [`DISCLAIMER.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/DISCLAIMER.md) | Autoware's Apache-2.0 licence, notice and disclaimer |

The Autoware repository holds no driving code itself: the packages live in the repositories it pins
([WP-M-01 §2](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md#2-starting-point)). For example
`autoware.repos` pins `autoware_core` at 1.9.0 and `autoware_universe` at
0.52.1.

## Inside `assurance/`

![Where each part is documented: the robotaxi with leader lines from its parts to six folders of assurance/ (hardware, concept, validation, production and operation, software, system) and what each holds.](https://github.com/TomcoGame/Autoware-Assurance-Stack/raw/main/tools/readme/figures/repository-map.svg)

*Illustration: positions are illustrative. Folder descriptions from the Layout table of [`assurance/README.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md#layout). Labels read from the work products by [`figures.py`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/tools/readme/figures.py); vehicle models CC BY 4.0, see [credits](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/tools/readme/models/CREDITS.md).*

The numbered folders follow the lifecycle, from management and concept through system, hardware and software
development to validation, operation and the safety case. The table of folders, with the standard clauses each one
answers, is in [`assurance/README.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md#layout). Each numbered folder has a README generated from
that table and the register.

| Folder | In short |
|---|---|
| [`00-assessment/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/00-assessment/README.md) | Gap assessment of upstream Autoware against the standards |
| [`01-management/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/README.md) | The register (WP-M-00), the strategy (WP-M-01), the plans, and the [decision register](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/decisions/README.md) |
| [`02-concept/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/02-concept/README.md) | Item definition, ODD, HARA, functional safety concept, SOTIF, TARA, AI safety requirements, fallback concept |
| [`03-system/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/03-system/README.md) to [`05-software/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/05-software/README.md) | System, hardware and software development |
| [`06-validation/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/06-validation/README.md) | Validation, SOTIF scenarios, fault injection, test operations, simulation credibility |
| [`07-supporting/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/07-supporting/README.md) | Configuration, change, problems, reviews, traceability, tool and component qualification |
| [`08-analyses/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/08-analyses/README.md) | ASIL decomposition, freedom from interference, DFA, FTA and FMEA, STPA |
| [`09-production-operation/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/09-production-operation/README.md) | Production, fleet operation, field monitoring, incident response, safety performance indicators |
| [`10-safety-case/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/10-safety-case/README.md) | The safety, SOTIF and cybersecurity cases; assessment and release records |
| [`case/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/case/README.md) | The safety case records (claims, evidence, defeaters) and the dashboard |
| [`trace/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/trace/README.md) | Trace data (to come) and the checks that run on the whole tree |
| [`tests/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/tests/test_tools.py) | Unit tests of the tools |

## Sources and generated files

Several documents are partly generated. The source is a YAML file, a table or a register; a generator writes the
tables, figures and summary blocks from it. In the hazard analysis, for example, the ratings are kept in
[`hara.yaml`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/02-concept/hara/hara.yaml) and [`hara.py`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/02-concept/hara/hara.py)
computes every ASIL and writes the tables of [WP-C-03](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/02-concept/WP-C-03-hara.md). Every generator
has a `--check` mode, and CI fails when a committed output is stale. The list of generators is in
[`assurance/README.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md#generated-content).

Generated blocks in a Markdown file sit between `<!-- BEGIN GENERATED: ... -->` and `<!-- END GENERATED: ... -->`.
Do not edit inside them: edit the source and run the generator.

## Work products and their header

Each work product is one Markdown file named after its identifier, such as
[`WP-C-01-item-definition.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/02-concept/WP-C-01-item-definition.md). It starts with a document
control header (work product, standard reference, version, status, ASIL or scope, author, reviewers, approver,
baseline), described in [`assurance/README.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md#document-control-header). The status in the
header must match the work product's row in the register; [`check_headers.py`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/trace/tools/check_headers.py)
fails otherwise.
