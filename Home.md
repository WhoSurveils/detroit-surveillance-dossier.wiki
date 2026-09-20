# Who Surveils Detroit?

> Who surveils Detroit — and what organizations, technology, laws, funding, and integrations make it possible?

This wiki documents surveillance infrastructure in Detroit, Michigan, and the public, private, regional, state, federal, and cross-border systems that materially connect to it.

The goal is to answer a simple question: **who surveils?**

That means separating the organizations that **operate**, **own**, **fund**, **provide**, **manufacture**, **integrate**, **procure**, **govern**, and **have documented access to** surveillance systems.

Detroit is particularly significant because its surveillance environment includes a large public-private camera program, police real-time video operations, regional and state systems, and an international border.

Claims in this wiki should be reproducible from the cited evidence. A relationship is documented only as far as the evidence establishes it.

---

## Start here

> **WIP — still getting everything together.** Pages and relationships will change as records are collected and validated.

### Who is surveilling

* [[Detroit Police Department]]
* [[City and County Surveillance Entities]]
* [[Private Camera Networks]]
* [[Detroit Public Schools]]
* [[Transit Surveillance]]
* [[Michigan State Police]]
* [[Michigan Department of Transportation]]
* [[Airport and Border Surveillance]]
* [[Federal Agencies]]

### Systems

* [[Project Green Light]]
* [[RTCC and Video Integration]]
* [[Private Camera Networks]]
* [[License Plate Readers]]
* [[Facial Recognition]]
* [[Body Worn Cameras]]
* [[Transit Surveillance]]
* [[MDOT and Traffic Systems]]
* [[Airport and Border Surveillance]]
* [[Mobile Surveillance]]
* [[Audio and Gunshot Detection]]

### Regional + federal

* [[Regional and Federal Integration]]
* [[Michigan Intelligence and Fusion Centers]]
* [[Federal Agencies]]
* [[UASI and Homeland Security Funding]]
* [[Airport and Border Surveillance]]
* [[Detroit Windsor Cross Border Systems]]

### Vendors + integrators

Only vendors with a documented Detroit-area relationship belong here.

* [[Axis Communications]]
* [[Genetec]]
* [[Project Green Light Vendors]]

Additional vendors will be added after Detroit-specific deployment, procurement, integration, or contractual evidence is established.

### Hardware

* [[Hardware Inventory]]
* [[Cameras]]
* [[License Plate Readers]]
* [[Mobile Surveillance]]
* [[Audio and Gunshot Detection]]
* [[Network and Cellular Hardware]]

### Laws + money

* [[Surveillance Legislation]]
* [[Procurement and Contracts]]
* [[Funding and Donations]]
* [[Votes]]

### Research

* [[Timeline]]
* [[People and Organizations]]
* [[Relationships]]
* [[Sources of Interest]]
* [[Open Leads]]
* [[Atlanta Cross Reference]]
* [[Boundaries]]

---

## Rules

This dossier follows an evidence-first standard.

A record is evidence of what the record actually establishes.

**Funding does not automatically establish access.**

**A contract does not automatically establish deployment.**

**A procurement authorization does not establish that the full authorized amount was spent.**

**A vendor's advertised capability does not establish that Detroit enabled or purchased that capability.**

**Interoperability does not establish active information sharing.**

**Participation or registration does not automatically establish continuous live monitoring.**

**Technical access does not automatically establish that the access is routinely exercised.**

**A product family does not establish an exact hardware model.**

**A historical deployment does not establish current operation.**

**Event-specific access does not establish standing access.**

Relationships involving contracts, donations, grants, employment, board membership, procurement, political action, integrations, information sharing, and government votes are documented as those relationships. Their existence alone does not establish wrongdoing, improper influence, or a conflict of interest.

Where records disagree, the discrepancy should be preserved rather than silently resolved.

Evidence status used throughout this wiki:

* **CONFIRMED**
* **FAMILY CONFIRMED — EXACT MODEL UNVERIFIED**
* **HISTORICALLY CONFIRMED — CURRENT STATUS UNVERIFIED**
* **CONTRACT CONFIRMED — DEPLOYMENT UNVERIFIED**
* **PLANNED**
* **PROPOSED**
* **SECONDARY SOURCE ONLY**
* **OPEN LEAD**
* **NOT ESTABLISHED**

---

## Common Intelligence Picture

### Project Green Light connects privately owned cameras to DPD

Detroit Police Department and the City of Detroit launched **Project Green Light Detroit on January 1, 2016**.

The program began with **eight gas stations**.

Project Green Light participants provide, install, operate, and maintain surveillance cameras at their own expense under requirements established by DPD and the City.

The City's current participant agreement requires at least four network-based surveillance cameras at a participating location and requires compatible storage and network infrastructure.

DPD approves the cameras and associated installation. Project Green Light sites are connected to DPD after a post-installation audit.

**Status: CONFIRMED**

See: [[Project Green Light]]

### Project Green Light is a public-private surveillance network, not simply a collection of City-owned cameras

The participating entity bears the cost of its cameras, network connection, storage, lighting, signage, and required cloud services.

The City describes the system as providing real-time camera connections between participating locations and DPD.

The Project Green Light agreement therefore documents an important ownership distinction:

**private participant → owns/provides infrastructure**

**DPD/City → establishes requirements and approves installation**

**DPD → receives access to the connected surveillance system**

The exact ownership arrangement for every historical or current Green Light installation has not yet been individually audited.

**Status: CONFIRMED at the program level**

See: [[Project Green Light]] and [[Private Camera Networks]]

### Project Green Light feeds connect to DPD's Real Time Crime Center

The City states that Project Green Light participants install high-definition cameras and network connections capable of consistently streaming video to DPD.

The City further states that DPD and the City devote staff to receiving, monitoring, and analyzing Project Green Light video feeds in the **Real Time Crime Center (RTCC)**.

DPD maintains a separate RTCC directive governing the center.

**Status: CONFIRMED**

See: [[RTCC and Video Integration]]

### The RTCC is part of DPD's Crime Intelligence function

DPD's RTCC directive places the Real Time Crime Center within the **Crime Intelligence Unit**.

Its stated purpose includes providing investigative support, identifying crime patterns and offenders, and providing immediate information to officers during criminal activity.

The directive describes the use of available camera feeds and other databases in providing actionable intelligence.

**Status: CONFIRMED**

See: [[Detroit Police Department]] and [[RTCC and Video Integration]]

### DPD policy documents virtual patrol of available camera feeds

A published DPD RTCC directive describes personnel assigned to **virtual patrol** continuously cycling through available camera feeds and observing locations for activity that may require a police response.

This establishes a documented DPD operational use of available camera feeds.

It does **not**, by itself, establish that every connected camera is continuously watched by a person.

**Status: CONFIRMED**

See: [[RTCC and Video Integration]]

### Project Green Light requires local and longer-term video storage

The current Project Green Light participant agreement requires footage to be stored on an approved SD/SDHC card and requires at least **30 days** of storage through a network-attached storage device or compatible cloud storage.

The participant bears this expense.

**Status: CONFIRMED**

See: [[Project Green Light]]

### Project Green Light has a controlled installer/integration architecture

DPD maintains approved Project Green Light vendors.

Its Tier One Installer Agreement requires Tier One installers to have:

* AXIS certification;
* AXIS camera reseller status;
* Approved Genetec Partner status; and
* the ability to provide a **Federation Key** to DPD.

The agreement also describes camera/NAS programming, cloud connection, network configuration, and point-to-point communications among potential installer responsibilities.

This is strong evidence of an **Axis/Genetec technical relationship within the Project Green Light architecture**.

It does **not yet establish that every Project Green Light camera is manufactured by Axis, an exact Axis camera model, or the exact Genetec software/version currently operated by DPD.**

**Status: CONFIRMED — architecture/vendor relationship**
**Exact deployed hardware/software: OPEN LEAD**

See: [[Axis Communications]], [[Genetec]], [[Project Green Light Vendors]], and [[Hardware Inventory]]

### DPD maintains an approved Project Green Light vendor ecosystem

The City's current approved-vendor page separates businesses into categories including:

* camera installers;
* cloud-storage vendors;
* sign vendors; and
* Green Light vendors.

This establishes that Project Green Light is supported by multiple private suppliers rather than a single installer.

Appearance on the City's approved-vendor list establishes approved-vendor status. It does **not** by itself establish how many Green Light sites a vendor installed, current revenue from the program, or continued service at a particular location.

**Status: CONFIRMED**

See: [[Project Green Light Vendors]]

### Facial recognition is separately governed by DPD policy

DPD maintains a facial-recognition directive.

The published policy limits facial-recognition use to specified investigations and states that a facial-recognition result is an **investigative lead** and cannot by itself serve as the sole ground for an arrest or arrest-warrant application.

The precise systems, databases, vendors, procurement history, audit history, and external information flows require separate validation.

**Status: CONFIRMED — DPD capability/policy**

See: [[Facial Recognition]]

---

## Boundaries

This wiki follows surveillance relationships outside Detroit when they materially connect back to Detroit.

That includes Wayne County, Michigan State Police, Michigan transportation and intelligence systems, regional transit, federal agencies, Detroit Metropolitan Wayne County Airport, and the U.S.-Canada border.

Their presence in the dossier does **not** mean that Detroit Police Department controls those systems.

Likewise:

* a federal grant does not establish federal access to the funded system;
* a regional network does not establish unrestricted regional access;
* a fusion-center relationship does not establish access to every participating agency's surveillance data;
* a private camera does not become City-owned because DPD can access it;
* a Green Light participant does not establish that every camera at that property is connected to DPD;
* Axis-compatible requirements do not establish an exact Axis camera deployment;
* Genetec partner/federation requirements do not establish every Genetec feature as enabled;
* ALPR interoperability does not establish a specific agency's ability to query Detroit records;
* participation in a task force does not establish database access;
* a camera visible in an image will not be assigned an exact model solely from its appearance.

Detroit's international-border environment also requires additional care.

CBP, DHS, bridge and tunnel operators, airport authorities, Canadian agencies, Michigan agencies, and Detroit agencies may operate separate systems in the same geographic area. Those systems will not be treated as one surveillance network unless records establish the connections between them.

See [[Boundaries]] for the complete methodology.
