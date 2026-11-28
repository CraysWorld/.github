# Find your way around CRAYS

CRAYS repositories cover four connected areas: personal tools, member and guest experiences, business operations and public websites. Start with what you want to understand or improve.

## Start here

| Your question | Read this |
| --- | --- |
| What is CRAYS building? | [CRAYS overview](https://github.com/CraysWorld) |
| How does the software fit together? | [Platform overview](https://github.com/CraysWorld/crays-platform) and [architecture](https://github.com/CraysWorld/crays-platform/blob/main/docs/architecture.md) |
| Which system handles bookings, documents or finance? | [Service guide](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md) |
| How can I contribute? | [Contributing](https://github.com/CraysWorld/crays-platform/blob/main/CONTRIBUTING.md) |

The account-based experiences share [one Member sign-in](https://member.crays.world). Website repositories describe individual concepts; shared application code connects their account and member journeys.

<a id="shared-application-and-platform-services"></a>

## Shared applications

| Repository | What you will find |
| --- | --- |
| [crays-platform](https://github.com/CraysWorld/crays-platform) | Public application code and integrations for Personal, Member and Work. Start here for the shared software. |
| [crays-web](https://github.com/CraysWorld/crays-web) — private | The composition that packages shared applications for the web preview. Its main page links to the release inputs on the preview branch. |
| [crays-openclaw](https://github.com/CraysWorld/crays-openclaw) — private | Development source packages for web, communication and personal-assistance work. This is an integration repository with several workstreams. |

Within **crays-platform**, [apps/web](https://github.com/CraysWorld/crays-platform/tree/main/apps/web) contains the shared web application, [apps/personal](https://github.com/CraysWorld/crays-platform/tree/main/apps/personal) contains the Personal frontend, and [modules/club-member](https://github.com/CraysWorld/crays-platform/tree/main/modules/club-member) contains the separately built Member browser module.

The [service guides](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md) lead to commerce with Vendure, hospitality with Qlo, finance with ERPNext, project work with Plane, collaboration with Nextcloud, and Chuck and social integrations.

<a id="websites-and-web-applications"></a>

## Websites and business concepts

| Repository | Purpose |
| --- | --- |
| [crays-club](https://github.com/CraysWorld/crays-club) | Club website source and its relationship to shared Member software. |
| [crays-coffee](https://github.com/CraysWorld/crays-coffee) | Coffee website, public pages and account-entry layouts. |
| [crays-gym](https://github.com/CraysWorld/crays-gym) — private | Gym website and related shared-platform development history. |
| [crays-shop](https://github.com/CraysWorld/crays-shop) | Public storefront and original Store application references. |
| [crays-pro](https://github.com/CraysWorld/crays-pro) | Business and franchise concepts, property and partner entry points. |
| [crays-franchise](https://github.com/CraysWorld/crays-franchise) — private | Franchise Investment OS interface, separate from the public Pro website. |
| [crays-org](https://github.com/CraysWorld/crays-org) | Association website, multilingual information and ecosystem directories. |
| [crays-web-codex](https://github.com/CraysWorld/crays-web-codex) | CRAYS Net, the Primal-derived Nostr web application. |
| [crays-fund](https://github.com/CraysWorld/crays-fund) — private | Fund website pages and assets. |
| [crays-world](https://github.com/CraysWorld/crays-world) — private | World website pages, assets and editable source. |

Award and Fun also belong to the website portfolio. Their source relationships are described in the [website map](repository-structure.md#eleven-website-compositions); they do not have separate repositories in this inventory.

<a id="mobile-applications"></a>

## Mobile and nearby communication

| Repository | Purpose |
| --- | --- |
| [crays-ios](https://github.com/CraysWorld/crays-ios) — private | Native CRAYS iOS application. Its own README links to design, implementation and integration records. |
| [CraysCircleApp-Android](https://github.com/CraysWorld/CraysCircleApp-Android) | Circle Android application for nearby, offline-first connections. |
| [crayscircle-ios](https://github.com/CraysWorld/crayscircle-ios) | Separate Circle iOS application project. |
| [crays-ble](https://github.com/CraysWorld/crays-ble) | Android and iOS components for Bluetooth-based communication. |
| [crays-circle-app](https://github.com/CraysWorld/crays-circle-app) | Circle project introduction and contribution documentation. |
| [dnc-protocol](https://github.com/CraysWorld/dnc-protocol) | Project documentation for decentralized device-to-device communication. |
| [crays-circle-admin-plus-vendor](https://github.com/CraysWorld/crays-circle-admin-plus-vendor) | Separate Circle administrator and vendor dashboard projects. |

Circle, BLE and the native CRAYS application are separate projects. Their platform requirements and implementation details belong in their own documentation.

## Upstream and historical projects

| Repository | Relationship |
| --- | --- |
| [calendar](https://github.com/CraysWorld/calendar) | Fork of Nextcloud Calendar. |
| [crm](https://github.com/CraysWorld/crm) | Fork of Frappe CRM. |
| [primal-web-app](https://github.com/CraysWorld/primal-web-app) | Upstream-reference fork for the Primal web application. |
| [openproject](https://github.com/CraysWorld/openproject) | Archived historical project. |
| [twenty](https://github.com/CraysWorld/twenty) | Archived historical project. |
| [.github](https://github.com/CraysWorld/.github) | This organization profile and shared documentation. |

Original licenses and authorship remain with each component. A fork's presence here does not by itself mean that CRAYS uses it in a current product.

## Source versions and access

There are **26 repositories: 19 public and 7 private**, checked against GitHub on 28 November 2026. Private links require access.

For an exact implementation version, follow the component README and its source records. The [platform source catalog](https://github.com/CraysWorld/crays-platform/blob/main/docs/source-index.json), [native source map](native-source-map.md), [source availability](source-and-license-status.md) and [verification records](verification-records.md) hold the detailed version, preservation and licensing information.

A repository branch and a running release can have different versions. These guides explain the projects and their source locations; they do not certify completion of every product workflow.
