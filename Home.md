# Austria Smartmeter for Home Assistant — Documentation

Welcome to the documentation hub for the **Austria Smartmeter** custom integration
(domain `asm`). It retrieves energy data from Austrian grid operator web portals and
publishes it into Home Assistant.

> **This wiki documents two lines of the integration at the same time.**
> Use the tables below to pick the right document — or go straight to
> **[Current (1.2.x)](#-current-line--integration-12x)** or
> **[Archived (1.1.8)](#-archived-line--integration-118)**.

---

## 🚦 Which documentation do I need?

| Your situation | Read |
| :--- | :--- |
| You run the **pre-release 1.2.0-beta.1** from branch `HA2026_09_dev` (Home Assistant 2026.9+) | **[Current documentation](#-current-line--integration-12x)** |
| You run **v1.1.8** from `main`, or any older release | **[Archived documentation](#-archived-line--integration-118)** |
| You want to understand *why* something is built the way it is | [Architecture Design Document](Architecture-Design-Document) |
| You want to understand *how* it works module by module | [Software Design Document](Software-Design-Document) |
| You want to see the flows and diagrams | [Workflow Diagrams](Workflow-Diagrams) |
| You want to add another grid operator | [Adding a New Provider](Adding-a-New-Provider) |

---

## 🟢 Current line — integration 1.2.x

**Branch `HA2026_09_dev`** · version **1.2.0-beta.1** (pre-release) · requires
**Home Assistant 2026.9+**

| Document | Contents |
| :--- | :--- |
| 📐 **[Architecture Design Document (ADD)](Architecture-Design-Document)** | Requirements, system context, component decomposition, 12 architectural decisions (AD-1…AD-12), cross-cutting concerns, deltas vs. 1.1.8, quality attributes, risks and the roadmap. |
| 🧩 **[Software Design Document (SDD)](Software-Design-Document)** | Module inventory, class diagram, the three interface contracts, component-by-component design, sequence diagrams, error handling matrix, localisation, build/verify/release process, traceability. |
| 🗺️ **[Workflow Diagrams](Workflow-Diagrams)** | The GitDiagram repository map (17 components, 23 connections) plus the setup, update, login, entity-creation and state-class workflows. |
| 🛠️ **[Adding a New Provider](Adding-a-New-Provider)** | Step-by-step developer guide for the current architecture, with a full adapter skeleton and a test checklist. |

### What is new in 1.2.x

* **Netz Niederösterreich works**: the login endpoint typo is fixed, the modern metering
  point API is used (with automatic legacy fallback), readings are parsed from the real
  response shape and converted from kWh to Wh.
* **Home Assistant 2026.9 compatibility**: `entry.runtime_data`, `ConfigFlowResult`,
  read-only `OptionsFlow.config_entry`, `integration_type`.
* **Correct statistics semantics**: period-based consumption is no longer declared as a
  cumulative `total_increasing` meter reading.
* **Brand images** shipped inside the integration (icon + logo, light + dark).
* **Diagnostics** with credential redaction, downloadable from the integration page.
* **Smaller dependency surface**: only `lxml` remains; `requests` and `python-dateutil`
  come from Home Assistant Core.

---

## 🗄️ Archived line — integration 1.1.8

**Branch `main`** · version **1.1.8** · Home Assistant 2025.12 era

These pages are kept unchanged for reference. They describe the design **before** the
2026.9 modernisation and still contain the Netz NÖ login defect that was fixed on the
current line.

| Document | Notes |
| :--- | :--- |
| 🗄️ **[Design Documentation 1.1.8 (ACD + SDD)](Archive-1.1.8-Design-Documentation)** | The former front page of this wiki, preserved verbatim, with an added list of known defects. |
| 🗄️ **[Extend the integration to support a new energy provider](Extend-the-Austria-Smartmeter-integration-to-support-a-new-energy-provider)** | The former provider guide for the 1.1.8 architecture. |

> Migrating from 1.1.8 to 1.2.x is a **breaking change**: 1.2.x needs Home Assistant
> 2026.9 or newer. `hacs.json` pins `homeassistant: 2026.9.0`, so HACS only offers the
> release to compatible systems. Existing entity ids and unique ids are unchanged.

---

## 📦 Supported providers

| Provider | 1.1.8 | 1.2.x |
| :--- | :--- | :--- |
| **Wiener Netze** | ✅ | ✅ |
| **Netz Niederösterreich (EVN)** | ❌ login broken | ✅ |
| **Stromnetz Graz** | 🚧 planned | 🚧 planned |
| e-netze.at (issue #3) | ❌ | ❌ requested |
| energiedaten.at (issue #4) | ❌ | ❌ requested |

---

## 🔗 Project links

| | |
| :--- | :--- |
| Repository | <https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant> |
| Releases | <https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant/releases> |
| Latest pre-release | [1.2.0-beta.1](https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant/releases/tag/1.2.0-beta.1) |
| Issues | <https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant/issues> |
| Pull requests | <https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant/pulls> |
| README — current line 1.2.x (installation, entities, troubleshooting) | [README.md @ `HA2026_09_dev`](https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant/blob/HA2026_09_dev/README.md) |
| README — archived line 1.1.8 | [README.md @ `main`](https://github.com/acdcnow/AustrianSmartMeter-for-Home-Assistant/blob/main/README.md) |
| Design documents — archived line 1.1.8 | [Archive-1.1.8-Design-Documentation](Archive-1.1.8-Design-Documentation) |

### Reference material

* Home Assistant developer docs — [Config entries](https://developers.home-assistant.io/docs/config_entries_index/), [Fetching data](https://developers.home-assistant.io/docs/integration_fetching_data/), [Brand images](https://developers.home-assistant.io/docs/core/integration/brand_images).
* Repository architecture map generated with [GitDiagram](https://gitdiagram.com/acdcnow/austriansmartmeter-for-home-assistant).

---

*This is a community project and is not affiliated with any Austrian grid operator.*
