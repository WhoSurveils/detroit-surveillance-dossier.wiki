# Project Green Light

**Program:** Project Green Light Detroit (PGLD)
**Operator / access holder:** Detroit Police Department
**Participants:** Private businesses, property owners, and other participating locations
**Launch:** January 1, 2016
**Original pilot:** 8 gas stations
**Reported locations, 2024:** 1,030
**Primary police monitoring point:** [[RTCC and Video Integration|Detroit Police Department Real Time Crime Center]]

Project Green Light is Detroit's public/private camera-integration program.

Participating locations provide qualifying surveillance infrastructure while the Detroit Police Department receives remote access to connected video.

The program is important because the cameras are not simply a network of City-owned police cameras.

Under the standard agreement, participating entities generally provide and maintain the site infrastructure while DPD and the City establish technical requirements and DPD receives access to qualifying video.

## How it works

The standard relationship is:

```text
PARTICIPATING BUSINESS / PROPERTY
        │
        ├── cameras
        ├── Internet connection
        ├── network infrastructure
        ├── local/cloud storage
        ├── lighting
        └── Project Green Light identification
        │
        ▼
APPROVED INSTALLATION
        │
        ├── DPD/City equipment requirements
        ├── approved installer
        └── post-installation requirements
        │
        ▼
PROJECT GREEN LIGHT VIDEO SYSTEM
        │
        ├── Genetec relationship
        └── Axis technical requirements
        │
        ▼
DETROIT POLICE DEPARTMENT
        │
        ▼
REAL TIME CRIME CENTER
        │
        ├── live access
        ├── recorded access
        ├── virtual patrol
        ├── incident monitoring
        └── evidence extraction
```

Private ownership does not mean police lack access.

Police access does not mean DPD owns the cameras.

## Origin

Project Green Light launched on **January 1, 2016** with eight gas stations.

The City's program agreement states that approximately 25% of violent crimes reported in Detroit between 10 p.m. and 8 a.m. during the first half of 2015 occurred within 500 feet of a gas station.

The original participating locations agreed to provide surveillance cameras, lighting, Project Green Light identification, and other required infrastructure.

The program later expanded beyond gas stations.

## Expansion

The standard agreement contemplated participation by locations including:

* schools
* retail establishments
* food-service establishments
* multi-family dwellings
* mixed-use developments

By October 2018, the City reported **425 participating businesses**.

DPD's 2024 Charter-Mandated Annual Report reported:

**1,030 Project Green Light locations**

That figure should not be interpreted as 1,030 cameras.

A location can contain multiple cameras.

It also should not automatically be interpreted as 1,030 independently owned businesses.

| Date         |               Reported scale | Status                     |
| ------------ | ---------------------------: | -------------------------- |
| January 2016 |               8 gas stations | **CONFIRMED**              |
| October 2018 | 425 participating businesses | **HISTORICALLY CONFIRMED** |
| 2024         |              1,030 locations | **CONFIRMED**              |

Older City webpages containing lower program counts are useful historical records but should not be used as the current count.

## Participant infrastructure

Under the standard Project Green Light agreement, the participant is responsible for providing and maintaining required site infrastructure.

Documented participant responsibilities include:

* surveillance cameras
* camera installation
* Internet connectivity
* network equipment
* storage
* applicable cloud service
* lighting
* electricity
* Project Green Light signage/identification
* maintenance
* required upgrades

This means Project Green Light should not be described simply as a City-purchased camera network.

## Cameras

The standard agreement requires at least **four network-based IP surveillance cameras** unless different requirements apply to the particular location.

The City describes Project Green Light cameras as high-definition 1080p cameras.

Camera brands and models must meet City/DPD requirements.

### Current hardware status

| Component                    | What is established                                     | Status                                        |
| ---------------------------- | ------------------------------------------------------- | --------------------------------------------- |
| Network surveillance cameras | Required at participating locations                     | **CONFIRMED**                                 |
| Minimum camera count         | Standard agreement requires at least four               | **CONFIRMED**                                 |
| Resolution                   | City describes 1080p HD cameras                         | **CONFIRMED**                                 |
| Axis relationship            | Installer/camera architecture requirements              | **CONFIRMED**                                 |
| Exact camera models          | Not yet established across the network                  | **OPEN LEAD**                                 |
| PoE switch                   | Gigabit PoE switching appears in installer requirements | **FAMILY CONFIRMED — EXACT MODEL UNVERIFIED** |
| Edge storage                 | Axis-approved SD/SDHC card requirement                  | **CONFIRMED**                                 |
| NAS/cloud storage            | At least 30 days required                               | **CONFIRMED**                                 |
| Genetec                      | Documented PGL video-system relationship                | **CONFIRMED**                                 |
| Internet gateway/router      | Exact hardware not established                          | **OPEN LEAD**                                 |
| Cellular gateway             | Deployment not established                              | **NOT ESTABLISHED**                           |

See: [[Hardware Inventory]]

## Axis Communications

[[Axis Communications]] has a documented technical relationship with Project Green Light.

The Tier One Installer Agreement requires proof of:

* Axis certification
* Axis camera reseller status

The participant agreement also requires an Axis-approved SD/SDHC card in each camera.

These records establish an Axis relationship with the program architecture.

They do **not** establish that every Project Green Light camera is manufactured by Axis.

They also do not establish the exact model installed at any particular location without site-specific evidence.

## Genetec

[[Genetec]] is part of the documented Project Green Light architecture.

The Tier One Installer Agreement requires installers to have:

* Approved Genetec Partner status
* capability to provide a Federation Key to DPD

A 2025 DPD evidence policy provides additional confirmation by specifically identifying:

**Project Green Light video evidence from the Genetec System**

as a category of video evidence handled by DPD.

This establishes a Genetec relationship independently of vendor marketing.

It does not establish that every Genetec feature is enabled.

## Federation

Project Green Light Tier One installer requirements include the ability to provide a **Federation Key to DPD**.

This establishes federation capability within the architecture.

It does not establish that arbitrary outside Genetec customers can access Detroit video.

Any external federation relationship must be established separately.

See: [[Regional and Federal Integration]]

## Storage

Project Green Light uses multiple layers of storage.

### Camera storage

The standard agreement requires an approved SD/SDHC card in each camera.

### NAS / cloud storage

Participants must provide at least **30 days** of video storage using:

* network-attached storage; or
* compatible cloud-based storage

The participant generally bears the associated cost.

### Police evidence

Project Green Light footage extracted by DPD can become police evidence.

DPD's evidence policy specifically addresses extraction of Project Green Light video from the Genetec system.

The retention period for participant video should therefore not automatically be applied to copies extracted into DPD evidence systems.

Those are separate records.

## Network connection

Participants provide the Internet connection necessary to connect qualifying cameras.

Project Green Light documentation establishes requirements for network capacity and approved switching infrastructure.

The basic path is:

```text
CAMERA
  │
  ▼
PARTICIPANT NETWORK
  │
  ├── PoE switching
  ├── edge/local storage
  └── Internet connection
  │
  ▼
VIDEO / INTEGRATION ENVIRONMENT
  │
  ▼
DPD
  │
  ▼
REAL TIME CRIME CENTER
```

Exact routers, firewalls, broadband providers, cellular gateways, and carriers should be documented from site-specific evidence.

## DPD access

The standard Project Green Light agreement authorizes DPD to remotely access participating cameras.

That includes:

* live video
* recorded video

The agreement provides for this technical access at all times.

That does **not** mean every camera is continuously watched.

## Monitoring

DPD's ability to access Project Green Light video and DPD's actual monitoring practices are separate questions.

The standard participant agreement states that DPD monitoring occurs at its discretion and does not obligate DPD to monitor every participant camera continuously.

DPD's Real Time Crime Center policy separately documents **periodic virtual patrol** of Project Green Light locations.

During an identified incident, RTCC personnel may continue monitoring relevant cameras while the incident is active.

The distinction is:

| Function                                      | Established                       |
| --------------------------------------------- | --------------------------------- |
| Remote live access                            | **Yes**                           |
| Remote recorded-video access                  | **Yes**                           |
| Periodic virtual patrol                       | **Yes**                           |
| Incident-specific monitoring                  | **Yes**                           |
| Every camera continuously watched by a person | **No evidence establishing this** |

See: [[RTCC and Video Integration]]

## Real Time Crime Center

Project Green Light feeds are available through DPD's [[RTCC and Video Integration|Real Time Crime Center]].

The RTCC is part of DPD's Crime Intelligence Unit.

City and DPD records describe RTCC personnel receiving, monitoring, and analyzing surveillance information.

Project Green Light is one documented component of that environment.

It should not be assumed to be the RTCC's only surveillance input.

## Evidence extraction

Project Green Light footage is used for more than real-time situational awareness.

DPD's evidence policy specifically identifies Project Green Light video from the Genetec system as video evidence that can be extracted.

The policy requires documentation associated with video extraction, including information concerning:

* the source/location
* date and time
* system
* circumstances of extraction

This creates another relationship:

```text
PROJECT GREEN LIGHT CAMERA
        │
        ▼
GENETEC / PGL ENVIRONMENT
        │
        ▼
DPD EXTRACTION
        │
        ▼
POLICE EVIDENCE
```

The original participant retention period and DPD evidence retention are separate issues.

## Installers

Project Green Light uses an approved-installer structure.

### Tier One

Tier One installer requirements include:

* Axis certification
* Axis reseller status
* Approved Genetec Partner status
* required DPD qualifications/training
* Federation Key capability

Tier One work can include:

* camera configuration
* storage configuration
* network configuration
* cloud connection
* bandwidth verification
* system maintenance

### Tier Two

Tier Two installers operate under a separate agreement and obtain required cameras/accessories through qualified Tier One suppliers.

Installations are subject to City/DPD requirements and applicable audit/approval processes.

The documented relationship is:

```text
CITY / DPD REQUIREMENTS
        │
        ▼
TIER ONE SUPPLIER / INTEGRATOR
        │
        ▼
TIER TWO INSTALLER
        │
        ▼
PARTICIPATING LOCATION
        │
        ▼
APPROVAL / AUDIT
        │
        ▼
DPD CONNECTION
```

## Approved vendors

The City maintains approved Project Green Light vendor lists.

Current or historical approved categories include camera installation and cloud/storage services.

Approved-vendor status means the vendor is eligible to provide specified services within the program.

It does not establish:

* the number of installations performed
* which current locations use the vendor
* the amount paid to that vendor
* access by the vendor to all PGL footage
* continued service at every historical installation

See: [[Project Green Light Vendors]]

## Commercial corridors

Project Green Light expanded beyond individual businesses into commercial-corridor arrangements.

In October 2018, the City described Corktown as its second Project Green Light commercial corridor.

The corridor model allowed multiple nearby businesses to participate and coordinate camera coverage.

This represents another form of private surveillance integration rather than a separate DPD-owned camera network.

See: [[Private Camera Networks]]

## Funding

Project Green Light combines private participant spending with public infrastructure and staffing.

### Participant spending

Under the standard agreement, participants generally pay for required site infrastructure including:

* cameras
* installation
* connectivity
* network equipment
* storage
* cloud services
* lighting
* maintenance

Participant costs should not be counted as DPD camera procurement unless records establish a City purchase.

### Public spending

The City has separately funded police-side infrastructure and related public-safety systems.

City recovery material has referenced an **$8 million Project Green Light investment**.

That figure should remain separate from actual verified expenditures until underlying:

* appropriations
* contracts
* purchase orders
* amendments
* invoices

are reconstructed.

**Funding authorization ≠ actual expenditure.**

See:

* [[Funding and Donations]]
* [[Procurement and Contracts]]

## Access model

| Entity             | Documented relationship                                      |
| ------------------ | ------------------------------------------------------------ |
| Participant        | Provides/maintains qualifying site infrastructure            |
| DPD                | Receives remote access to qualifying live and recorded video |
| RTCC               | Police monitoring/analysis environment                       |
| City/DPD           | Establishes program technical requirements                   |
| Approved installer | Installs/configures qualifying systems                       |
| Genetec            | Documented video-system relationship                         |
| Axis               | Documented technical/equipment relationship                  |
| Outside agencies   | Access must be established individually                      |

## Relationship summary

| Entity                    | Relationship                                   | Status              |
| ------------------------- | ---------------------------------------------- | ------------------- |
| Detroit Police Department | Administers/accesses PGL video                 | **CONFIRMED**       |
| RTCC                      | Receives/monitors PGL video                    | **CONFIRMED**       |
| Private participants      | Provide qualifying surveillance infrastructure | **CONFIRMED**       |
| Genetec                   | Video/integration architecture                 | **CONFIRMED**       |
| Axis                      | Technical/equipment architecture               | **CONFIRMED**       |
| Approved installers       | Install/configure participant systems          | **CONFIRMED**       |
| Wayne County              | Standing PGL access                            | **NOT ESTABLISHED** |
| Michigan State Police     | Standing PGL access                            | **NOT ESTABLISHED** |
| FBI                       | Standing PGL access                            | **NOT ESTABLISHED** |
| DHS                       | Standing PGL access                            | **NOT ESTABLISHED** |
| CBP                       | Standing PGL access                            | **NOT ESTABLISHED** |
| ICE                       | Standing PGL access                            | **NOT ESTABLISHED** |

## Timeline

| Date            | Event                                                                     |
| --------------- | ------------------------------------------------------------------------- |
| 2015            | City/DPD develops program following analysis of crime around gas stations |
| January 1, 2016 | Project Green Light launches with eight gas stations                      |
| 2016 onward     | Program expands beyond original gas-station pilot                         |
| October 2018    | City reports 425 participating businesses                                 |
| 2018            | Corktown announced as second PGL commercial corridor                      |
| October 2022    | RTCC directive documents PGL virtual-patrol practices                     |
| 2024            | DPD reports 1,030 Project Green Light locations                           |
| 2025            | DPD evidence policy identifies PGL video evidence from the Genetec system |

See: [[Timeline]]

## Atlanta cross-reference

Detroit's Project Green Light and Atlanta's Operation Shield / Connect Atlanta occupy similar research categories because each involves surveillance beyond cameras directly owned by the municipal police department.

They should not be treated as technically identical.

The Atlanta dossier is useful for identifying questions to ask about Detroit, including:

* private camera ownership
* police access
* video-management platforms
* federation
* integrators
* RTCC/VIC architecture
* evidence extraction
* regional access
* federal access
* funding

Every Detroit relationship requires independent Detroit evidence.

See: [[Atlanta Cross Reference]]

## What is not established

Current evidence does not establish that:

* DPD owns every Project Green Light camera
* every PGL camera is manufactured by Axis
* every site uses identical equipment
* every camera is continuously watched
* 1,030 locations means 1,030 cameras
* 1,030 locations means 1,030 independently owned businesses
* every historical participant remains connected
* every Genetec capability is enabled
* Genetec federation gives arbitrary outside agencies access
* facial recognition automatically runs against PGL video
* LPR automatically runs against PGL video
* federal agencies have standing access
* the City's $8 million figure represents $8 million spent purchasing participant cameras
* an approved installer has access to every PGL system

See: [[Boundaries]]

## Open leads

### Cameras

* Identify exact currently approved camera manufacturers.
* Identify exact Axis models deployed at documented Detroit locations.
* Determine whether non-Axis cameras are currently approved.
* Build a site-specific camera inventory where public evidence permits.
* Locate installation manuals/specification sheets.
* Identify camera firmware families where relevant.
* Identify Ethernet/Wi-Fi capabilities.
* Identify FCC IDs for radio-equipped hardware where applicable.
* Identify OUIs for confirmed Ethernet/Wi-Fi hardware.
* Separate product-family identification from exact-model identification.

### Genetec

* Identify the exact current Genetec product.
* Determine whether the current platform is Genetec Security Center.
* Identify software version.
* Identify enabled modules.
* Identify server architecture.
* Identify storage architecture.
* Determine whether Genetec Federation is actively configured beyond DPD's required connection.
* Identify active federation relationships.
* Identify organizations possessing federation credentials.
* Determine whether audit logs document external access.
* Determine whether other Detroit departments share the same Genetec environment.

### Axis

* Identify exact deployed camera families.
* Identify exact models.
* Identify hardware revisions.
* Identify firmware.
* Identify FCC IDs where applicable.
* Identify MAC/OUI ranges useful for confirmed equipment identification.
* Determine whether Axis edge analytics are enabled.
* Determine whether camera-side object analytics are used.
* Determine whether every current installation still requires Axis hardware or only Axis-compatible components.

### Network infrastructure

* Identify approved PoE switches.
* Identify exact switch manufacturers/models.
* Identify routers.
* Identify firewalls.
* Identify broadband providers.
* Determine whether Comcast participation includes connectivity, installation, or both.
* Identify locations using fiber.
* Identify locations using cable broadband.
* Determine whether any sites use fixed wireless.
* Determine whether any sites use cellular backhaul.
* Identify cellular routers/modems if deployed.
* Identify carriers.
* Identify antennas.
* Identify FCC IDs and OUIs for confirmed network hardware.

### Storage

* Identify common NAS manufacturers/models.
* Identify approved SD/SDHC cards and capacities.
* Determine actual edge-storage duration.
* Identify cloud-storage architecture by vendor.
* Identify geographic hosting where records establish it.
* Determine encryption requirements.
* Determine access logging.
* Determine participant access to cloud recordings.
* Determine DPD access to participant cloud accounts.
* Determine deletion behavior after minimum retention expires.

### RTCC

* Identify PGL-facing RTCC servers.
* Identify operator workstation hardware.
* Identify display/video-wall hardware.
* Identify VMS architecture.
* Identify network segmentation.
* Identify whether PGL is integrated with CAD.
* Identify whether PGL is integrated with 911 event data.
* Determine whether incident location automatically surfaces nearby cameras.
* Determine whether LPR events can surface associated PGL cameras.
* Determine whether ShotSpotter events can surface associated PGL cameras.
* Determine whether UAS video can enter the same environment.

### Facial recognition

* Determine whether still images extracted from PGL can be submitted to DPD facial recognition.
* Determine whether this occurs manually or through an integration.
* Determine whether any real-time facial-recognition capability exists.
* Do not infer real-time facial recognition from ordinary Genetec capability.
* Identify documented cases, policies, audits, or reports connecting PGL footage to facial-recognition searches.

### License plate recognition

* Determine whether any PGL cameras provide LPR.
* Identify any PGL participant locations with dedicated LPR cameras.
* Determine whether Genetec AutoVu is involved.
* Determine whether LPR information is integrated into the RTCC.
* Determine whether ordinary PGL video is processed for plate information.
* Separate manual plate review from automated LPR.

### Outside access

For each agency below, determine whether it has:

1. no documented access;
2. case-specific request capability;
3. indirect access through DPD;
4. standing query access;
5. live access;
6. federation access.

Research:

* Wayne County
* Wayne County Sheriff
* Michigan State Police
* Michigan intelligence/fusion centers
* FBI
* DHS
* HSI
* CBP
* ICE
* US Marshals Service
* ATF
* DEA
* neighboring municipal police departments

Do not convert the ability to request video into direct system access.

### Participants

* Obtain current participant list.
* Determine whether the City publishes historical participant lists.
* Identify participant start/end dates.
* Determine how disconnected participants are handled.
* Identify large multi-location participants.
* Identify schools.
* Identify apartment/multi-family properties.
* Identify hotels.
* Identify parking facilities.
* Identify hospitals/medical properties.
* Identify religious institutions where documented.
* Identify commercial corridors.
* Determine whether public buildings participate through the same program.

### Installers and integrators

For every approved vendor:

* determine approval dates;
* identify Tier One/Tier Two status;
* identify installations attributable to the vendor;
* identify contracts with the City separately from private participant purchases;
* identify Axis certification;
* identify Genetec certification;
* identify cloud services;
* identify network equipment used;
* identify corporate ownership changes;
* identify subcontractors;
* determine whether installers retain remote administrative access.

### Funding

* Reconstruct the City's reported $8 million PGL investment.
* Identify appropriations.
* Identify contracts.
* Identify amendments.
* Identify purchase orders.
* Identify grant funding.
* Identify federal funding.
* Identify state funding.
* Identify private/philanthropic funding.
* Separate participant spending from City spending.
* Separate RTCC spending from participant-camera spending.
* Separate authorized amounts from actual expenditures.

### Retention

Establish separate retention rules for:

* camera edge storage;
* participant NAS;
* participant cloud storage;
* Genetec-accessible recordings;
* DPD exports;
* evidence copies;
* investigative clips;
* screenshots;
* metadata;
* access logs;
* audit logs.

The 30-day participant requirement should not be applied automatically to DPD evidence.

### Governance

* Locate every version of the participant agreement.
* Compare historical technical requirements.
* Locate historical installer agreements.
* Identify major policy changes.
* Identify Council/BOPC actions affecting PGL.
* Identify audits.
* Identify Inspector General findings if any.
* Identify litigation affecting access or retention.
* Identify public-records disputes relevant to PGL.
* Determine whether current surveillance-technology oversight rules apply to upgrades of the existing system.

### Images

Obtain verified images of:

* original eight participating gas stations where identifiable;
* current PGL locations;
* physical green lights/signage;
* cameras at confirmed PGL locations;
* network/storage hardware where publicly visible;
* RTCC PGL monitoring;
* confirmed Axis models;
* confirmed Genetec interfaces where officially published.

Classify each image:

* **A — actual Detroit deployment**
* **B — generic image of exact confirmed product**
* **C — product-family example**
* **D — illustrative only**

Never present C or D as the hardware shown at a Detroit location.

See [[Open Leads]] for the citywide research queue.

## Sources

| Source                                                                                                                                                                                                                      | Supports                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [Project Green Light Detroit](https://detroitmi.gov/departments/police-department/project-green-light-detroit)                                                                                                              | Program description and RTCC relationship                            |
| [Project Green Light Partnership Agreement](https://detroitmi.gov/departments/police-department/project-green-light-detroit/agreements/partnership-agreement)                                                               | Participant infrastructure, access, storage and program requirements |
| [Project Green Light Agreements](https://detroitmi.gov/departments/police-department/project-green-light-detroit/agreements)                                                                                                | Current agreement index                                              |
| [Tier One Installer Agreement](https://detroitmi.gov/departments/police-department/project-green-light-detroit/agreements/tier-one-installer-agreement)                                                                     | Axis, Genetec, federation and installer requirements                 |
| [Tier Two Installer Agreement](https://detroitmi.gov/departments/police-department/project-green-light-detroit/agreements/tier-two-installer-agreement)                                                                     | Tier Two relationship                                                |
| [Approved Vendors](https://detroitmi.gov/departments/police-department/project-green-light-detroit/approved-vendors)                                                                                                        | Approved installer/service ecosystem                                 |
| [Estimated Costs](https://detroitmi.gov/departments/police-department/project-green-light-detroit/estimated-costs-get-involved)                                                                                             | Participant cost examples                                            |
| [DPD Directive 203.14 — Real Time Crime Center](https://detroitmi.gov/sites/detroitmi.localhost/files/2024-03/203.14-Real-Time-Ctime-Cneter-RTCC-Policy_10-13-2022.pdf)                                                     | RTCC and virtual-patrol practices                                    |
| [DPD Directive 306.1 — Evidence Property](https://detroitmi.gov/sites/detroitmi.localhost/files/events/2025-07/306.1%20EVIDENCE%20PROPERTY%20FOR%20POLICY%20COMMITTEE%20VOTE%207-8-25%20revised%20for%207-10-25%20Vote.pdf) | PGL evidence from Genetec system                                     |
| [DPD 2024 Charter-Mandated Annual Report](https://detroitmi.gov/sites/detroitmi.localhost/files/2025-12/2024AnnualReport.pdf)                                                                                               | 1,030-location count                                                 |
| [Corktown PGL Commercial Corridor](https://detroitmi.gov/news/businesses-along-michigan-avenue-join-form-corktown-project-green-light-commercial-corridor)                                                                  | 2018 scale and corridor expansion                                    |
| [Detroit Roadmap to Recovery — Safety in the City](https://playbook.detroitmi.gov/articles/chapter-8-safety-city)                                                                                                           | City investment context                                              |

See [[Sources of Interest]] for the complete source ledger.
