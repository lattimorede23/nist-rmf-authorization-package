# NIST RMF Authorization Package | TDPW-1

![Framework: NIST RMF](https://img.shields.io/badge/Framework-NIST%20RMF-5266a5?style=flat-square) ![Controls: SP 800-53 Rev 5](https://img.shields.io/badge/Controls-SP%20800--53%20Rev%205-5266a5?style=flat-square) ![Environment: Fictional lab](https://img.shields.io/badge/Environment-Fictional%20lab-64748b?style=flat-square)

**A fictional Air Force workstation | GRC / ISSO skills demonstration**

| 21 documented controls | 10 simulated assessment checks | 7 open findings |
| :---: | :---: | :---: |
| System security plan | Security control assessment | POA&M remediation tracking |

---

## About This Project

This repository contains a scoped, fictional NIST Risk Management Framework (RMF) authorization package built to demonstrate practical GRC (Governance, Risk, and Compliance) and ISSO (Information System Security Officer) documentation skills relevant to Department of Defense and Air Force cybersecurity roles.

Everything in this repository — the system, the unit, the personnel, and the findings — is **fictional**. It was created as a training and portfolio exercise to practice producing authorization artifacts the way they would be developed for a real Air Force information system under NIST SP 800-37 Rev 2, using NIST SP 800-53 Rev 5 controls and Air Force implementation guidance such as AFI 17-101, *Risk Management Framework (RMF) for Air Force Information Technology*.

No content in this repository describes a real Air Force program, system, or individual.

## The Fictional System

**Tactical Data Processing Workstation (TDPW-1)**

| Attribute | Detail |
|---|---|
| System Owner | 88th Air Base Wing (88 ABW), Wright-Patterson Air Force Base, Dayton, OH |
| Purpose | Processes and stores Sensitive But Unclassified (SBU) operational and logistics data supporting base operations |
| Environment | Standalone Windows 11 Enterprise workstation, not domain-joined, located in a controlled access facility |
| Classification | Unclassified // FOUO |
| FIPS 199 Impact Level | Moderate |
| Framework | NIST RMF (SP 800-37 Rev 2), controls from NIST SP 800-53 Rev 5 |
| Authorizing Official | Fictional 88 ABW Designated Authorizing Official (DAO) |

TDPW-1 was designed as a realistic but simplified system: a single, non-networked workstation with a narrow data-processing mission. This keeps the authorization boundary small enough to fully document in a portfolio project while still requiring genuine RMF judgment calls — control tailoring for a standalone architecture, compensating controls in place of network-based protections, and realistic findings around patch management and multi-factor authentication on an air-gapped asset.

## Deliverables

| File | Description |
|---|---|
| [`SSP.md`](./SSP.md) | **System Security Plan** — system identification, environment/architecture, FIPS 199 categorization, applicable overlays and tailoring decisions, 21 documented NIST SP 800-53 Rev 5 controls across AC, AU, CM, IA, SC, and SI families, and assigned roles/POCs. |
| [`POAM.md`](./POAM.md) | **Plan of Action and Milestones** — 7 open findings in table format, each with weakness ID, description, severity, responsible office, scheduled completion date, resources required, and current status. |
| [`SCA.md`](./SCA.md) | **Security Control Assessment Summary** — assessment scope and SP 800-53A methodology, 10 controls tested with test method/expected/actual results and Satisfied / Other Than Satisfied findings, plus an overall assessment summary and authorization recommendation. |
| [`Continuity-and-Disaster-Recovery.md`](./Continuity-and-Disaster-Recovery.md) | **Continuity and Disaster Recovery Plan** — proposed recovery targets, backup procedures, and response steps for the simulated workstation. |

The core authorization documents distinguish design status, assessment results and remediation status. Of 21 selected SSP controls, 10 were assessed in the fictional SCA (6 Satisfied, 4 Other Than Satisfied). Four SCA findings and three additional ISSO self-assessment findings map to the seven open POA&M entries. MP-5 is an additional media-transport finding outside the selected SSP control count. This is a scoped exercise, not a complete baseline assessment or an actual authorization.

## Why This Project

This package was built to demonstrate the ability to produce authorization-quality RMF documentation independently: correctly applying FIPS 199 categorization, selecting and tailoring an SP 800-53 control baseline, writing control implementation statements in assessor-ready language, and translating assessment results into a tracked POA&M. These are the core work products of an ISSO or GRC analyst supporting a DoD authorization effort.

## Disclaimer

This is a training and portfolio artifact only. The system, organization, personnel, and findings described are entirely fictional and do not represent any actual Air Force system, unit, or individual.
