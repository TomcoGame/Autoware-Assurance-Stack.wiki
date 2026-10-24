This wiki explains the **Autoware Assurance Stack**: the assurance work for a driverless urban robotaxi built on
[Autoware](https://github.com/autowarefoundation/autoware), kept in a fork of the Autoware repository. The fork
leaves the upstream content as it is and adds the assurance work products in
[`assurance/`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md) and the checks that run on them.

> [!WARNING]
> Everything in this project is a **draft prepared for engineering review**. Nothing is certified, assessed or
> approved for driverless operation, and no work product has passed verification review, confirmation review or
> assessment. A document existing does not mean the activity behind it is done. Do not use anything here to put a
> vehicle on the road.

## What the project is

![Concept illustration: a white robotaxi on Autoware approaches a crosswalk. Autoware's planned path is red; the independent safety monitor's envelope is blue and ends at a stop wall before a pedestrian; a parked minivan hides the kerb; the ODD limits are shown as tags. Stamped: concept illustration, the safety monitor is not built yet, draft for engineering review.](https://github.com/TomcoGame/Autoware-Assurance-Stack/raw/main/tools/readme/figures/scene.svg)

*Concept illustration, not output of the system. Labels are read from the work products by
[`figures.py`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/tools/readme/figures.py); vehicle models CC BY 4.0, see [credits](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/tools/readme/models/CREDITS.md).*

- **The system.** A geofenced urban robotaxi: driverless passenger transport on public urban roads inside a mapped
  geofence, with a remote operations centre. The reference configuration and the decisions behind it are in
  [WP-M-01 §3.1](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md#31-reference-configuration).
- **The software.** Upstream Autoware, unmodified, at the versions pinned in
  [`repositories/autoware.repos`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/repositories/autoware.repos). Autoware was not developed to the safety
  standards below and has no safety case; this project has to argue for it
  ([WP-M-01 §2](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md#2-starting-point)).
- **The safety architecture.** An independent safety monitor on its own hardware, between Autoware and the
  drive-by-wire system, checks every command and can stop the vehicle on its own; Autoware stays QM
  ([WP-M-01 §6](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md#6-safety-architecture-argument)).
- **The framework.** UL 4600 is the main framework because there is no driver to fall back on. ISO 26262,
  ISO 21448, ISO/SAE 21434, ISO/PAS 8800 and Automotive SPICE 4.0 supply the methods and evidence. See
  [Standards at a glance](Standards-at-a-glance).

## Status

![Assurance dashboard: the assurance state, work products by status and by gate, decisions waiting on the safety authority, and the safety case records. The same values are in the table below.](https://github.com/TomcoGame/Autoware-Assurance-Stack/raw/main/assurance/case/figures/dashboard.svg)

*Generated from the work-product register, the decision register and the safety case records by
[`dashboard.py`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/case/tools/dashboard.py). How to read it: [Reading the assurance status](Reading-the-assurance-status).*

| Indicator | Value |
|---|---|
| Assurance state | Before G0: hazard analysis draft |
| Work products in the register | 91 (24 draft, 67 skeleton) |
| Work products approved or baselined | 0 |
| Decisions waiting on the safety authority | 0 open |
| Decisions applied | 33 |
| Safety case claims | 0 |
| Evidence items | 0 |
| Open defeaters | 0 |

## Where to start

| If you want to | Read |
|---|---|
| Find your way around the files | [How the repository is organized](How-the-repository-is-organized) |
| Understand what the project is building towards | [What is a safety case?](What-is-a-safety-case) |
| See which standard does what | [Standards at a glance](Standards-at-a-glance) |
| Know who decides what, and how a question is asked | [How decisions are made](How-decisions-are-made) |
| Look up an identifier or a term | [Glossary](Glossary) |
| Change something | [Contributor guide](Contributor-guide) |
| Review or assess the work | [For the assessor](For-the-assessor) |

The work products themselves start at [`assurance/README.md`](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/README.md), the
[work-product register (WP-M-00)](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/WP-M-00-work-product-register.md) and the
[assurance strategy (WP-M-01)](https://github.com/TomcoGame/Autoware-Assurance-Stack/blob/main/assurance/01-management/WP-M-01-assurance-strategy.md).
