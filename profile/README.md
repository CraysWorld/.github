# CRAYS

### Connecting people, places and the teams behind them.

CRAYS develops a connected digital environment for community, hospitality and everyday life. It brings together personal tools, memberships, places, activities and the business software used to run them.

A member, a guest and a venue operator interact with the same place in different ways. CRAYS builds the applications that connect those perspectives: discovering a place, managing membership, planning an experience, exchanging messages and handling the work behind a service.

**Agentic Life** is the product direction behind that connection. Someone can describe an intention—such as a stay with training, work and people to meet—and receive help turning it into choices, authorised actions and traceable results. Chuck is the personal-assistance experience, supported by OpenClaw, CRAYS skills and controlled connections to the services people use.

[Read the product vision](https://github.com/CraysWorld/crays-platform/blob/main/docs/product-vision.md)

[Explore the platform](https://github.com/CraysWorld/crays-platform) · [Find a repository](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md) · [Contribute](https://github.com/CraysWorld/crays-platform/blob/main/CONTRIBUTING.md)

## Four businesses, connected through shared applications

**Clubs, Gym, Coffee and Shop/Retail** are the four customer businesses: hospitality and community, training and wellbeing, food and drink, and shopping. Each has its own customer journey and operating needs.

Personal, Member and Work are the application areas connecting those businesses. Pro provides the professional entry point for the network.

## What we are building

| Area | Who it serves | What it brings together |
| --- | --- | --- |
| **Personal** | Individuals | Places, conversations, personal tools, training and assistance from Chuck. |
| **Member** | Members and guests | Membership, club and gym experiences, stays, activities, services and documents. |
| **Work** | Teams and venue operators | Projects, finance, hospitality, documents and the tasks behind member and guest services. |
| **Pro** | Property owners, operators and business partners | CRAYS concepts, franchise opportunities and ways to develop or support a project. |

The websites introduce each concept. The shared Member area connects the account-based experiences through [one Member sign-in](https://member.crays.world), with access determined by the person's membership and role.

## People and places

Club, Coffee and Gym connect community with physical places and activities. Their digital experiences cover discovery, membership and the relationship between a person and a venue.

The planned Connections experience distinguishes **Socializing, Business and Dating**, locally at a venue or across selected communities. People choose their purpose and visibility; introductions depend on consent from both sides.

Personal brings places, conversations and individual tools into one workspace. **Chuck** is the personal-assistance part of this work. **OpenClaw** supplies underlying agent components; it is one part of the implementation behind Chuck. Place-discovery development focuses on **Foursquare**.

[Personal and Chuck](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/personal-and-chuck.md) · [Member and Club source](https://github.com/CraysWorld/crays-platform/blob/main/apps/web/README.md) · [Mobile projects](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md#mobile-applications)

## Chuck, OpenClaw and skills

**Chuck** connects conversation with useful actions across personal life, training, places and operator work. **OpenClaw** provides the agent foundation; CRAYS adds account and business context, approved skills, permissions, workflows and traceable results. The scope includes web and native interfaces, memory controls, communication channels and the separate Hermes evaluation-lab direction.

A request can become a map, a training plan, an event choice, a document or a booking action. Each tool acts within the person's permitted context and the responsible service's rules.

[Chuck, OpenClaw and skills](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/agents-and-skills.md)

## Gym is a complete member and studio experience

Gym covers training plans, exercise discovery, workout recording, nutrition, recipes, wearable imports, sleep and recovery views, progress, habits, coaching, private reports, classes, membership, the Gym shop and studio operations.

The programme brings together **CRAYS TRAIN** for training continuity, **wger and RepDB** for exercise/food and media integration, **OpenBody and OpenSet** for exercise identities and workout exchange, and **OpenWearables, Apple Health and other wearable connections** for permitted health data. **Nutrition1M+ and Recipe1M+** extend the nutrition, recipe, ingredient, portion and image work.

[Gym tools and member journeys](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/gym-training-health.md)

## The shared Core connects the experience

CRAYS Core and its Business Context Graph connect a person to the relevant account, organisation, membership, property and purpose. The applications use that context to work with specialist services while keeping private health data, business records and social activity under their respective permissions.

Personal includes **VIF conversations, Explore, Spots and Chuck**. Member connects Club and Gym journeys; Work connects the operator's tasks, relationships, documents, events and financial follow-up. Separate native applications carry the device-specific experience.

## The work behind an experience

Consider an activity offered by a club. A member needs to discover it, see the relevant details and receive a clear booking result. The operator needs to manage the offer, track the order and handle the related accounting or follow-up work.

CRAYS develops the connections between those steps. It combines its own applications, account rules and integration code with established open-source systems:

| System | Its role |
| --- | --- |
| **OpenClaw and CRAYS skills** | Agent orchestration and approved tools behind Chuck. |
| **TRAIN, wger and OpenWearables** | Training, exercise/nutrition and wearable-data integration. |
| **Buzz** | Events, programmes, schedules, speakers and participation. |
| **Twenty** | Customer relationships, companies and commercial follow-up. |
| **Vendure** | Commerce, carts and orders. |
| **Qlo** | Hospitality content and accommodation-related integration. |
| **Frappe / ERPNext** | Business administration, finance and accounting. |
| **Plane** | Projects, tasks and operational follow-up. |
| **Nextcloud** | Files, documents and collaboration. |
| **Postiz** | Social publishing and delivery. |
| **Nostr and Primal-derived applications** | Social communication and network experiences. |

The example explains the product direction. Individual integration guides describe the available implementation and remaining work. The [component map](https://github.com/CraysWorld/crays-platform/blob/main/docs/component-inventory.md) connects the wider product scope to source and observed AWS services.

[Explore the integrations](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md) · [Understand the architecture](https://github.com/CraysWorld/crays-platform/blob/main/docs/architecture.md) · [View the architecture diagram](https://github.com/CraysWorld/.github/blob/main/docs/architecture-overview.md)

## Websites and business concepts

| Area | Projects |
| --- | --- |
| Community and hospitality | [Club](https://github.com/CraysWorld/crays-club), [Coffee](https://github.com/CraysWorld/crays-coffee) and [Gym](https://github.com/CraysWorld/crays-gym). |
| Business and commerce | [Pro](https://github.com/CraysWorld/crays-pro), [Shop](https://github.com/CraysWorld/crays-shop) and the [Franchise Investment OS](https://github.com/CraysWorld/crays-franchise). |
| Association and network | [Org](https://github.com/CraysWorld/crays-org) and [Net](https://github.com/CraysWorld/crays-web-codex). |
| Wider portfolio | Fund, World, Award and Fun; see the [website map](https://github.com/CraysWorld/.github/blob/main/docs/repository-structure.md#eleven-website-compositions). |

**[CRAYS Pro](https://www.crays.pro)** introduces the business concepts and the ways property owners, franchise candidates, operators, investors, vendors and suppliers can get involved. Its Property Intelligence direction connects property and location evidence with separate format assessments, economics, design and the work towards opening a location.

Some repositories are private. The [repository guide](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md) explains their purpose and where related public code can be found.

## Build with us

CRAYS work spans web and mobile interfaces, business integrations, personal assistance and communication. Contributions can improve an accessible interface, explain a workflow, strengthen an API contract or make an error state easier to understand.

Start with the [platform overview](https://github.com/CraysWorld/crays-platform), choose an area from the [service guide](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md), then read [Contributing](https://github.com/CraysWorld/crays-platform/blob/main/CONTRIBUTING.md).

Component licenses and original authorship remain documented with the code. [Licenses](https://github.com/CraysWorld/crays-platform/blob/main/LICENSING.md) · [Source availability](https://github.com/CraysWorld/.github/blob/main/docs/source-and-license-status.md) · [Historical projects](https://github.com/CraysWorld/.github/blob/main/docs/legacy-projects.md)
