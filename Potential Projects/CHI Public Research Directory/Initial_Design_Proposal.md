# CHI Public Research Directory

**Initial Design Proposal / Preliminary system design / Discussion draft**

**Meta-project affiliation:** Public-facing component of the CHI Integrated Digital System (CHIIDS)

**Potential work locations:** This file may remain with the Public Research Directory opportunity in CHI-StudentResearch while the proposal is under discussion. If a SoW launches implementation, work may be documented in a CHIIDS implementation repository, META-CHIIDS, the CHI public website, and/or participating project repositories. These are candidate locations until scope is agreed.

## 1.0 Purpose and design intent

Research at the Center for Holistic Integration (CHI) develops across teams, disciplines, and semesters. One project may produce a paper, a performance, several software components, and a body of student work. Each output has its own audience, credits, and place of record. A reader encountering any one of them needs a way to discover the larger inquiry and the people advancing it.

The Public Research Directory is one proposed service within the public-facing component of CHI’s Integrated Digital System (CHIIDS). It gives each participating project one maintained public destination. A master index on the CHI website and links from associated meta-projects lead to that destination. A project page describes the work in terms a visitor can use, credits individual contributions, and directs the reader to original sources. Internally, keeping the page current gives successive student teams a way to inherit responsibility for describing their work.

### 1.1 Outcomes for three readers

**Prospective student** Find a project aligned with an interest, identify a task a mentor has confirmed is available, and learn how to propose a contribution of the student’s own.

**Researcher or collaborator** Follow an idea across projects, identify who produced a particular resource, and locate the source to cite, view, use, or extend.

**Project steward** Correct a fact once, identify which public views use it, and verify that the correction has reached those views.

### 1.2 Scope of the pilot

Start with the Self-Aware Room (SAR), then add a second project with a confirmed connection. The pilot would establish whether a small team can maintain reliable public records at a reasonable cost. The design can proceed while SAR installation is pending and while the student research chat interface remains unpublished. Kazi Islam, who led development of that interface, could propose and lead this pilot as one Spring 2027 research direction.

## 2.0 Public location and navigation

The proposed front door is a Research Directory item in the main navigation of the [<u>CHI website</u>](https://sites.google.com/view/chi-citytech/home). For the pilot, the directory and SAR page would live on that site. A reader can enter through the index or go directly to SAR from a meta-project page, repository README, poster QR code, or other participating publication channel.

### 2.1 Master directory sketch

The following shows the proposed contents of the directory landing page with one pilot entry. Labels and routes are illustrative.

| **Directory element** | **Example display and action**                                                                                                                   |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Research Directory    | Explore CHI projects, the people working on them, and ways to participate.                                                                       |
| Browse projects       | Browse all projects by name or select a meta-project. An opportunity filter would show projects with a current, approved opening.                |
| Project entry         | Self-Aware Room (SAR) — How can a room observe activity, interpret a change, and decide how to respond? • Balanced Blended Space • View project. |
| Bring your own idea   | A link to CHI’s student engagement process lets students propose an interest even when a project has no listed opening.                          |

### 2.2 One destination, several routes

Selecting SAR in the alphabetical index or from Balanced Blended Space opens the same page. Returning to a meta-project lets the visitor explore related projects. A second confirmed affiliation adds a route to SAR. It does not require a copy of the page. Each project retains its identifier if its title or affiliations change. Before a public address changes, the steward checks inbound links and provides a forwarding route at the former address.

### 2.3 Admission and overlap

Create a page when an activity has a distinct objective, a responsible team, and enough continuing work or output to warrant a maintained account. Reuse an existing suitable CHI page. If a component grows into a sustained inquiry, give the new project its own identifier and retain the link to the originating work. Concluded projects remain discoverable with their dates and credits; participation listings can close independently.

### 2.4 Browsing and contributing from a project page

Each project page is a growing collection. Visitors can enter through a paper, follow a demonstration, explore a related project, and contribute another item along the way. The initial SAR paper, video, and repository are starting entries. A page can accept any number of papers, videos, designs, repositories, explanatory notes, or suggested connections, including several of the same kind from different contributors.

#### Explore the collection

A short selection chosen by the project team introduces the work. “Browse all contributions” opens the full collection, with filters by material type and a view of recent additions. Each entry gives a title, credit, source link, and a sentence explaining why it belongs here. A paper can point to the demonstration it describes; a demonstration can point to a component or project that extends it.

#### Follow a connection

A “Related projects” area invites lateral browsing. Give each link a descriptive label such as “Shares a sensing component” or “Applies this method in performance,” followed by a brief explanation. Store the two project IDs, the relationship, who proposed it, and its confirmation status. Show a return link where it makes sense: “extends” on one page becomes “extended by” on the other. Maintainers can nominate useful connections across meta-project boundaries.

#### Contribute an item or suggest a connection

Offer this action on every public project page. A contributor supplies the title or target project, source URL when available, creator credit, and a short account of its relevance. The page steward checks the source, attribution, and relationship before publishing. When the same resource is submitted for two projects, retain one resource record and both contextual notes. Keep submitter and creator as separate fields so suggesting someone’s paper preserves the author’s credit.

#### Read further in Zotero

Where a team maintains a public Zotero collection or group library, link directly to its project bibliography. Individual entries can offer both “Read the paper” at the original host and “View citation in Zotero.” Distinguish publications produced by the team from contextual readings. The steward confirms the public destination and access before the link appears.

## 3.0 Records and relationships

The master directory is an index over linked records. A project has one identity even when several teams describe it or several meta-projects provide routes to it. The pilot can represent these records in a small editable table or versioned file. The distinctions below should survive a later change of platform.

| **Record**               | **Minimum content**                                                                    | **Relationship and use**                                                                                      |
|--------------------------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Project                  | Stable ID, title, question, short summary, steward, phase, last review, public address | One directory entry per project ID. The summary also supplies its index listing.                              |
| Meta-project affiliation | Project ID, meta-project ID, description of connection, confirmation source            | A project can have several affiliations. Each meta-project can display several projects.                      |
| Resource                 | Resource ID, title, type, creator or publisher as credited, original URL               | One resource can appear on several pages. Its original credits and citation follow it.                        |
| Project–resource link    | Project ID, resource ID, role, short contextual note                                   | Record whether the team produced, used, or extended the resource. Another team can describe a different role. |
| Contribution             | Person or team, credited role, project or resource ID, source of credit                | Distinguish authorship of an article from contributions to the project it describes.                          |
| Opportunity              | Task, project ID, mentor, prerequisites, contact route, availability and review date   | The mentor confirms availability. A project can be active while a particular task is pending or closed.       |
| Revision                 | Record ID, changed fields, evidence, reviewer, release decision and date               | Keep a review history internally. Public views receive the approved fields.                                   |

### 3.1 A shared component

Suppose two teams use the same control component. Record it once, credit its original developers, and add two links explaining what each project does with it. If one team extends it, record the extension and its contributors. This is a test case. The second project and the particular component would be confirmed by both teams before the relationship appears publicly.

## 4.0 Worked project page: Self-Aware Room

Proposed visitor view. The resource titles link to their existing public records. The project description below could be reviewed for the pilot.

### Self-Aware Room (SAR)

How can a room turn physical activity into a structured observation, interpret what may have happened, and decide whether and how to respond? SAR explores that question through room-scale research in Balanced Blended Space. The framework traces activity from sensing and interpretation through rules governing a response and the dispatch of commands to media systems.

**Explore the research context** Balanced Blended Space (BBS). The SAR article describes the project’s development within BBS and the Blended Reality Performance System research trajectory.

### Read, watch, and explore the work

**Research article** [<u>The Self-Aware Room: A Framework for Operational Self-Awareness in Evolvable Blended Environments</u>](https://academicworks.cuny.edu/ny_pubs/1398/) David B. Smith, August 18, 2026. Use the CUNY Academic Works record to cite the paper and read the project’s conceptual and methodological framework.

**Project video** [<u>CHI-SAR-CET-Projects</u>](https://vimeo.com/1257560121) Published on Vimeo by the Center for Holistic Integration. Follow the video link to view the project material.

**Technical repository** [<u>CHI-CityTech/Self-Aware-Room</u>](https://github.com/CHI-CityTech/Self-Aware-Room) Follow the primary repository to explore the working materials. A student considering a contribution should confirm the task and its dependencies with the project team.

Additional routes on the SAR page would include “Browse all papers and media,” “Suggest a resource or connection,” and “Explore related projects.” “SAR bibliography in Zotero” would appear once the team supplies a verified public collection link. A reader could follow the BBS connection directly to its CHI page.

### People, current work, and participation

The public layout would place verified project roles alongside the people responsible and retain resource-specific credits above. A participation area would show mentor-confirmed tasks, their prerequisites, and an approved CHI contact route.

Editorial note for the pilot: the three linked sources establish an article, a video listing, and a repository. Confirm individual team and production credits, the current project contact, and any open opportunity with the team before release. Sensor placement is used in Section 6.0 as a hypothetical update.

## 5.0 Evidence, stewardship, and publication

Authority attaches to a particular claim. A project steward can approve a new public summary while relying on another source for its bibliographic details. The reviewer should be able to locate the evidence for each material change.

| **Claim**                              | **Source or responsible person**                                  | **Editorial action**                                                                              |
|----------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Paper title, author, date              | CUNY Academic Works publication record                            | Transcribe the citation and preserve the original link.                                           |
| Video title and credits                | Vimeo listing and credited production team                        | Attribute the listing to its publisher. Confirm individual roles with the team.                   |
| Repository contents or tested behavior | Repository revision, relevant documentation, or dated test record | Cite the file or test that supports the claim. Refer unresolved discrepancies to the maintainer.  |
| Open student task                      | Named mentor responsible for the task                             | Confirm availability, prerequisites, contact route, and when the listing should be checked again. |
| Cross-project affiliation              | Stewards of the participating projects                            | Agree on the relationship and on how each contribution is credited.                               |

### 5.1 Editorial workflow

A team member proposes a change to the maintained project record and supplies its source. An agent may assemble a draft or flag a disagreement between sources. The appropriate fact owner checks the claim, and the project lead approves the exact fields for public release. The publisher updates the project page and any affected directory view, then records which revision was published. A failed update stays pending until the public views have been checked.

At handoff, the outgoing steward identifies a successor, records the last published revision, and transfers outstanding questions. Within CHIIDS, the maintained project record ties the public page to its project identifier, steward, and approved revision. The pilot would determine how to maintain that record and pass approved changes to the CHI website. Only approved public fields would be available for reuse by the student chat interface.

### 5.2 Relationship to repository evaluation

The repository workflow in Section 2.2 of Kazi’s SoW produces findings and proposed amendments for maintainers. Directory publication begins with evidence from any approved source. Merging a README correction can trigger a review of the project description. Public release still requires a decision about wording, credits, and audience.

## 6.0 A change from submission to correction

This scenario tests the distinction between a project’s phase, the readiness of a particular task, and a student’s ability to act on a listing. The example assumes that a mentor confirms an opening for a SAR sensor-placement study while installation remains pending.

| **Step**            | **Decision or visible result**                                                                                                                                                                                                                     |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1\. Submit          | The mentor describes the placement question, site access needed, expected contribution, contact route, and review date. The task record links to SAR.                                                                                              |
| 2\. Review          | The project steward checks that the description promises planning work. If a draft implies students will collect live sensor data, the steward returns it for correction.                                                                          |
| 3\. Release         | After approval, the SAR page lists the placement study and contact route. The master directory can now include SAR in a view of projects with current openings. The project’s general research summary stays applicable.                           |
| 4\. Reuse and check | A student entering via BBS and one entering via the directory reach the same task. If the chat interface later consumes this record, it can describe the placement study and point to SAR. Its answer should preserve the installation dependency. |
| 5\. Correct         | If site access is delayed, the mentor revises availability to pending. The steward approves the revision. The publisher updates the task and removes SAR from the openings view if it has no other open task.                                      |
| 6\. Verify          | Check the direct page, the filtered directory, and any participating consumer against the same approved revision. If one view still advertises the opening, record the mismatch and retry or correct that view.                                    |

### 6.1 Implementation decision for the pilot

A Google Sites editor could publish the initial page and update the index manually from a reviewed record. This is a practical baseline for measuring duplicate effort and drift. An alternative would maintain approved fields in a versioned record and generate the public pages and index together, with the CHI site providing the entry point. Kazi could compare editing access, review history, link stability, correction effort, and handoff to a new steward before recommending a host or integration method.

## 7.0 Pilot evaluation and design decisions

The pilot should produce evidence that another team can use the directory and maintain it over time. SAR supplies the first example. The second participating team should be selected for an actual shared resource or documented affiliation, so the pilot tests overlap as well as publication.

| **Trial**               | **Evidence to collect**                                                                                                                                                     |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Discovery               | Ask a student to locate a mentor-confirmed task and explain what can begin now. Record the route taken and any mistaken assumption.                                         |
| Research and credit     | Ask an outside reader to find the SAR article, identify its author, and distinguish that credit from the video publisher and the repository owner.                          |
| Overlap                 | Enter through two meta-project routes and confirm the same project destination. For a shared resource, ask both teams to verify the credit and each project’s distinct use. |
| Revision and withdrawal | Run the change in Section 6.0. Compare all affected views before and after release and record effort, stale listings, and corrections.                                      |
| Stewardship             | Have a second student or maintainer update a record using the handoff instructions. Note where the process depended on undocumented knowledge.                              |

For the browsing trial, start a reader at the SAR article and ask them to discover another resource and explain its connection. Have two contributors suggest different papers for the same page. Verify that both approved entries remain visible with their own credits, and that readers can reach the public bibliography when available.

### 7.1 Decisions to carry into implementation

CHI would establish the common expectations for a stable page per project, accurate attribution, human approval, and discoverability across affiliations. Kazi and the participating teams could propose the storage format, authoring workflow, level of automation, and review schedule. Their recommendation should account for both the reader’s experience and the time a maintainer needs to publish a correction.

A completed pilot would leave a master directory sketch tested with readers, two reviewed project records, a documented example of overlap, and a publication and correction procedure another steward has used. These findings would inform a decision about broader adoption within CHIIDS and guide future reuse of its approved records by the student research chat interface.

## 8.0 Possible subprojects and semester contributions

The directory is a multi-semester proposal. A team could test shared-resource attribution by describing one component on two project pages and asking its creators to review the credits. Another team could study publication by tracing one approved change through the index and the public record. Either investigation could generate a useful semester result before the wider service is operational.

Keep candidate studies here until someone needs a separately selectable brief or a team assumes ongoing stewardship. A subproject can serve several meta-projects. Record how each participates and distinguish current “part of” relationships from historical “grew out of” relationships. A student who discovers the need for a shared capability can document that finding at closeout and link a later proposal back to it.

This exploratory design is maintained alongside the student opportunity during planning. CHIIDS is its proposed system affiliation. If stewardship changes, keep a link at the former location and update the opportunity and semester index.
