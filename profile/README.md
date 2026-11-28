# CRAYS

### Connecting people, places and the teams behind them.

CRAYS connects people, places and everyday services through its own **Core, GraphQL APIs and service adapters**. This shared foundation links personal assistance, memberships, training, stays, activities and the work behind them.

A person can discover a place, plan a stay, train, meet people and use services within a connected account experience. Operators work with the related bookings, relationships, documents, tasks and financial records. CRAYS carries identity, permissions and business context between those perspectives and the responsible specialist systems.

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

## Core, GraphQL and adapters

CRAYS's own platform connects the applications with specialist software. **Core** supplies the shared business context; **GraphQL** is the application API; **adapters** translate permitted actions and results between CRAYS and each service.

| CRAYS layer | Its role |
| --- | --- |
| **Core / Business Context Graph** | Connects people, accounts, organisations, properties, memberships and their relationships. Resolves the scope and permissions relevant to an action. |
| **GraphQL and application BFFs** | Give web, mobile and agent clients defined queries and commands. Validate the request and expose the permitted application view. |
| **Service adapters and gateways** | Connect to systems such as Vendure, Qlo, ERPNext, Buzz, Twenty, Plane and Nextcloud through their own contracts and identities. |
| **Workflows, events and receipts** | Link related actions, retain their outcomes and support follow-up, retries and reconciliation when a result is uncertain. |
| **Data and access boundaries** | Keep business, membership, personal and health records under their relevant ownership and permissions across the platform and provider databases. |

A member booking starts in an application, enters through its API, is checked against the person's account and property context, and reaches the responsible service through its adapter. The resulting order, capacity reservation and accounting entry stay related while retaining their distinct owners.

Chuck and its OpenClaw skills use these same controlled business operations. The browser and the agent do not gain unrestricted provider or database access.

[Architecture and API boundaries](https://github.com/CraysWorld/crays-platform/blob/main/docs/architecture.md) · [Adapters and service guides](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md) · [Architecture diagram](https://github.com/CraysWorld/.github/blob/main/docs/architecture-overview.md)

## People and places

Club, Coffee and Gym connect community with physical places and activities. Their digital experiences cover discovery, membership and the relationship between a person and a venue.

The planned Connections experience distinguishes **Socializing, Business and Dating**, locally at a venue or across selected communities. People choose their purpose and visibility; introductions depend on consent from both sides.

Personal brings **VIF conversations, Explore, Spots** and individual tools into one workspace. **Chuck** is the personal-assistance part of this work. **OpenClaw** supplies underlying agent components; it is one part of the implementation behind Chuck. **WhiteNoise and Marmot / MLS** are part of the private-messaging direction for conversations and groups; Nostr provides the network foundation. Voice and video calling has its own **Nospeak-derived Nostr signaling and WebRTC** integration. **Olas** informs Stories, **diVine** informs short-video Reels, and **Blossom** handles the media-storage boundary. The CRAYS relay-fleet implementation uses fiatjaf’s **Khatru**. Place-discovery development focuses on **Foursquare**.

[Personal and Chuck](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/personal-and-chuck.md) · [Member and Club source](https://github.com/CraysWorld/crays-platform/blob/main/apps/web/README.md) · [Mobile projects](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md#mobile-applications)

## Chuck, OpenClaw and skills

**Chuck** connects conversation with useful actions across personal life, training, places and operator work. **OpenClaw** provides the agent foundation; CRAYS adds account and business context, approved skills, permissions, workflows and traceable results. The scope includes web and native interfaces, memory controls, communication channels and the separate Hermes evaluation-lab direction.

A request can become a map, a training plan, an event choice, a document or a booking action. Each tool acts within the person's permitted context and the responsible service's rules.

[Chuck, OpenClaw and skills](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/agents-and-skills.md)

## Gym is a complete member and studio experience

Gym covers training plans, exercise discovery, workout recording, nutrition, recipes, wearable imports, sleep and recovery views, progress, habits, coaching, private reports, classes, membership, the Gym shop and studio operations.

The programme brings together **CRAYS TRAIN** for training continuity, **wger and RepDB** for exercise/food and media integration, **OpenBody and OpenSet** for exercise identities and workout exchange, and **OpenWearables, Apple Health and other wearable connections** for permitted health data. **Nutrition1M+ and Recipe1M+** extend the nutrition, recipe, ingredient, portion and image work.

[Gym tools and member journeys](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/gym-training-health.md)

## The work behind an experience

Consider an activity offered by a club. A member needs to discover it, see the relevant details and receive a clear booking result. The operator needs to manage the offer, track the order and handle the related accounting or follow-up work.

CRAYS develops the connections between those steps. It combines its own applications, account rules and integration code with specialist systems, data providers and open-source software:

| System | Its role |
| --- | --- |
| **Blossom** | Media storage and delivery for social content and private attachments. |
| **Buzz** | Events, programmes, schedules, speakers and participation. |
| **diVine** | Short-video and Reel publishing/playback reference. |
| **Foursquare** | Place discovery and governed Spot source/import workflows. |
| **Frappe / ERPNext** | Business administration, finance and accounting. |
| **Khatru (fiatjaf)** | Nostr relay framework behind the CRAYS relay-fleet implementation. |
| **Nextcloud** | Files, documents and collaboration. |
| **Nospeak / Nostr WebRTC** | Voice/video-call signaling reference and CRAYS calling integration. |
| **Nostr and Primal-derived applications** | Social communication and network experiences. |
| **Olas** | Story creation, media viewing and publishing reference. |
| **OpenClaw and CRAYS skills** | Agent orchestration and approved tools behind Chuck. |
| **Plane** | Projects, tasks and operational follow-up. |
| **Postiz** | Social publishing and delivery. |
| **Qlo** | Hospitality content and accommodation-related integration. |
| **Targomo** | Location intelligence, travel-time areas and routing for Property Intelligence. |
| **TRAIN, wger and OpenWearables** | Training, exercise/nutrition and wearable-data integration. |
| **Twenty** | Customer relationships, companies and commercial follow-up. |
| **Vendure** | Commerce, carts and orders. |
| **WhiteNoise and Marmot / MLS** | Private conversations and encrypted group-messaging integration. |

The example explains the product direction. Individual integration guides describe the available implementation and remaining work. The [component map](https://github.com/CraysWorld/crays-platform/blob/main/docs/component-inventory.md) connects the wider product scope to source and observed AWS services.

[Messaging, calls, Stories, Reels and relays](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/network.md) · [Explore the integrations](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md) · [Understand the architecture](https://github.com/CraysWorld/crays-platform/blob/main/docs/architecture.md) · [View the architecture diagram](https://github.com/CraysWorld/.github/blob/main/docs/architecture-overview.md)

## Websites and business concepts

| Area | Projects |
| --- | --- |
| Community and hospitality | [Club](https://github.com/CraysWorld/crays-club), [Coffee](https://github.com/CraysWorld/crays-coffee) and [Gym](https://github.com/CraysWorld/crays-gym). |
| Business and commerce | [Pro](https://github.com/CraysWorld/crays-pro), [Shop](https://github.com/CraysWorld/crays-shop) and the [Franchise Investment OS](https://github.com/CraysWorld/crays-franchise). |
| Association and network | [Org](https://github.com/CraysWorld/crays-org) and [Net](https://github.com/CraysWorld/crays-web-codex). |
| Wider portfolio | Fund, World, Award and Fun; see the [website map](https://github.com/CraysWorld/.github/blob/main/docs/repository-structure.md#eleven-website-compositions). |

**[CRAYS Pro](https://www.crays.pro)** introduces the business concepts and the ways property owners, franchise candidates, operators, investors, vendors and suppliers can get involved. Its Property Intelligence direction connects property and location evidence with separate format assessments, economics, design and the work towards opening a location. **Targomo** supplies location-intelligence capabilities such as travel-time areas and routing; CRAYS connects that evidence to its own property cases and format decisions.

Some repositories are private. The [repository guide](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md) explains their purpose and where related public code can be found.

## Build with us

CRAYS work spans web and mobile interfaces, business integrations, personal assistance and communication. Contributions can improve an accessible interface, explain a workflow, strengthen an API contract or make an error state easier to understand.

Start with the [platform overview](https://github.com/CraysWorld/crays-platform), choose an area from the [service guide](https://github.com/CraysWorld/crays-platform/blob/main/docs/services/README.md), then read [Contributing](https://github.com/CraysWorld/crays-platform/blob/main/CONTRIBUTING.md).

Component licenses and original authorship remain documented with the code. [Licenses](https://github.com/CraysWorld/crays-platform/blob/main/LICENSING.md) · [Source availability](https://github.com/CraysWorld/.github/blob/main/docs/source-and-license-status.md) · [Historical projects](https://github.com/CraysWorld/.github/blob/main/docs/legacy-projects.md)
