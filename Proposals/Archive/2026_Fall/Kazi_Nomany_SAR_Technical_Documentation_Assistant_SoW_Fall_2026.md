# Statement of Work

## Technical Documentation Assistant – Federal Work-Study

**Student:** Kazi Nomany<br>
**Supervisor:** Professor David B. Smith<br>
**Unit:** Center for Holistic Integration (CHI), New York City College of Technology<br>
**Primary Project:** Self-Aware Room (SAR)<br>
**Primary Working Environment:** CHI-CityTech GitHub Organization / Self-Aware-Room Repository<br>
**Term:** Fall 2026, continuing according to Federal Work-Study authorization and available hours

### 1. Purpose

Kazi Nomany will serve as a Federal Work-Study Technical Documentation Assistant supporting the Center for Holistic Integration and, initially, the Self-Aware Room research project.

The position will focus on developing, maintaining, and improving the technical documentation structures through which SAR research, implementation, testing, and project activity are coordinated. The work will occur primarily within GitHub, with the `CHI-CityTech/Self-Aware-Room` repository serving as the initial working environment while maintaining explicit connections to the larger CHI GitHub organization and its related meta-projects and research repositories.

The objective is not simply to produce documentation after technical work has been completed. Documentation will function as part of the research and development process itself: identifying incomplete specifications, exposing inconsistencies, connecting related research tasks, preserving architectural decisions, and making current work legible to future contributors.

A secondary research objective will be the exploration of AI-assisted and agentic development pathways as productivity tools for this work. Kazi will investigate where appropriately configured AI agents can improve repository navigation, issue analysis, documentation maintenance, cross-referencing, testing, and other repeatable workflows while preserving human review and architectural control.

### 2. Repository and Organizational Context

The Self-Aware Room repository contains multiple interconnected documentation tracks, including research, architecture, computational systems, sensors, audio, video, structure, experiments, operations, implementation code, and workstreams.

SAR also exists within a larger CHI repository ecosystem. Related repositories include CHI meta-projects and projects concerned with Blended Reality Performance Systems, CHI integrated digital systems, Bio-Aware Blended Spaces, student research, personalized AI systems, spatial audio, digital twins, documentary work, and other developing activities.

Kazi's work will therefore include both:

1. improving the internal coherence of the SAR repository; and
2. clarifying how SAR documents, issues, tasks, and research activities connect to the larger CHI GitHub organization.

The goal is to avoid isolated documentation structures and unnecessary duplication while maintaining clear ownership of project-specific material.

### 3. Primary Responsibilities

#### A. Repository Documentation Review and Maintenance

Kazi will review the existing SAR repository structure and identify areas in which documentation is incomplete, outdated, duplicated, inconsistent, difficult to navigate, or insufficiently connected to current implementation activity.

This work may include:

- reviewing repository README files and documentation indexes;
- checking links among specifications, implementation documents, experiments, issues, and code;
- identifying obsolete or superseded documents;
- identifying gaps between current research activity and canonical documentation;
- recommending improvements to naming, indexing, versioning, cross-referencing, and archival practices;
- helping maintain the existing SAR document-ID structure;
- ensuring that active work can be traced to appropriate specifications and research questions.

The purpose is not to redesign the repository unnecessarily. Existing structures should be retained where they work well and improved where they fail to support current research.

#### B. Connection of Research Tasks to Technical Documentation

The SAR repository contains a computational task and dependency framework intended to connect specifications, implementation tasks, testing, and milestones.

Kazi will help determine whether current research and development activities are adequately represented within this structure.

Work may include:

- mapping active GitHub issues to existing SAR task identifiers;
- identifying work occurring without a corresponding documented task or specification;
- identifying documented tasks that no longer accurately represent current research;
- connecting experiments and implementation results back to the canonical documents they inform;
- helping update task status, dependencies, issue references, and documentation links;
- identifying where work in another CHI repository creates a dependency or contribution to SAR.

The objective is to improve traceability between:

**Research Question → Specification → Task → GitHub Issue → Experiment / Implementation → Result → Revised Documentation**

rather than allowing these elements to develop independently.

### 4. Initial Technical Focus: Sensor Identity Architecture

One of the first substantive documentation areas will be the development and clarification of the SAR sensor identity system.

Current SAR documentation distinguishes among several forms of identity, including physical asset identity, Sensor UID, source identity, source-node identity, source-native frame identity, and canonical SAR object identity.

Kazi will assist in clarifying and documenting these relationships.

Initial work may include:

- reviewing the existing sensor inventory and computational mapping;
- helping define the requirements for a persistent **Sensor UID**;
- distinguishing Sensor UID from inventory `asset_id`, runtime `source_id`, `source_node_id`, and downstream `object_id`;
- identifying which identifiers are persistent across sessions and which are runtime-specific;
- determining how one physical device may expose multiple logical streams;
- determining how replacement, relocation, reconfiguration, or recalibration of a sensor affects identity;
- documenting the mapping between physical equipment and computational sources;
- helping develop examples and validation cases for the identity model.

The intended outcome is a Sensor UID specification sufficiently clear that future sensor teams can assign identifiers consistently without inventing project-specific conventions.

### 5. Initial Technical Focus: Streaming Profiles

Kazi will also assist in extending and organizing the SAR streaming-profile documentation.

SAR currently defines a generalized Shared Streaming Contract and an Audio Streaming Profile. Additional modalities are expected to conform to the shared contract while extending it with modality-specific requirements.

Kazi's work may include supporting development of profiles for areas such as:

- video;
- depth or spatial sensing;
- motion or IMU;
- environmental sensing;
- proximity or distance;
- control/event streams;
- physiological or bio-aware sensing;
- other sensor types introduced through ongoing SAR research.

The work will focus particularly on determining what belongs in the universal streaming contract and what belongs in a modality-specific profile.

This may require documenting requirements for:

- source identification;
- modality declaration;
- frame ordering;
- timestamps and clock quality;
- units and measurement conventions;
- sampling characteristics;
- payload structures;
- validity and confidence information;
- calibration metadata;
- spatial information;
- latency;
- status and failure conditions;
- provenance;
- retention and replay requirements.

Profiles should extend the common SAR contract rather than create parallel or incompatible ingestion systems.

### 6. Specification Reconciliation

As SAR has developed rapidly, some earlier documents represent architectural stages that have since been generalized or refined.

Kazi will help identify these situations and recommend appropriate treatment.

Where older documents and newer specifications differ, the objective will be to determine whether a document should be:

- revised;
- explicitly mapped to a newer contract;
- retained as historical material;
- superseded and archived; or
- reframed as an implementation example rather than a normative specification.

The purpose is to preserve useful intellectual history without allowing multiple incompatible specifications to appear simultaneously authoritative.

### 7. Agentic and AI-Assisted Workflow Exploration

An additional area of investigation will be the use of AI-assisted and agentic workflows to improve productivity within SAR and the broader CHI GitHub environment.

Kazi will explore how AI agents or agent-like development workflows might assist with repetitive, high-context, or cross-repository tasks such as:

- repository and documentation inspection;
- locating related specifications across large documentation trees;
- identifying broken or outdated links;
- detecting terminology inconsistencies;
- comparing specifications with implementation artifacts;
- tracing GitHub issues to relevant documentation;
- proposing cross-references among related documents;
- summarizing changes across branches or pull requests;
- identifying potentially obsolete documentation;
- generating initial documentation scaffolds;
- assisting with test-case generation;
- checking conformance against documented schemas or contracts;
- examining dependencies across SAR and other CHI repositories;
- preparing review material for human decision-making.

The purpose of this work is not to maximize automation for its own sake. Kazi will evaluate which tasks benefit from agentic assistance, which require direct human judgment, and where automated workflows introduce unacceptable ambiguity, error, or loss of provenance.

Agentic systems used in this work should support rather than replace normal GitHub review procedures. Changes to canonical documentation, architecture, or specifications will remain subject to human review and approval.

Where promising workflows emerge, Kazi will document:

- the task being supported;
- the agent or tool configuration;
- required context and permissions;
- expected inputs and outputs;
- human review points;
- known limitations;
- repeatability;
- potential integration into future CHI workflows.

This work may contribute to a reusable CHI approach for agent-assisted repository and research management.

### 8. Development Environment

GitHub will be the primary shared environment for version control, review, issue tracking, and documentation.

The supervisor currently works primarily in **Visual Studio Code**, and VS Code may therefore provide a useful common environment for collaboration, demonstrations, and agent-assisted experimentation. However, a specific Integrated Development Environment is not required.

The choice of IDE, editor, extensions, command-line tools, or AI-assisted development environment will be discussed collaboratively based on:

- compatibility with the SAR repository;
- Git and GitHub integration;
- support for Markdown and relevant programming languages;
- agentic or AI-assistance capabilities;
- reproducibility;
- security and permissions;
- ease of use;
- the student's existing experience;
- suitability for future student contributors.

Where a particular tool becomes important to the workflow, its configuration should be documented sufficiently for another collaborator to reproduce the environment.

### 9. GitHub Workflow

GitHub will be the primary collaborative working environment for this position.

Kazi will be expected to work through normal repository practices, including:

- branches;
- commits;
- issues;
- pull requests;
- Markdown documentation;
- cross-repository links;
- issue references;
- version history;
- review and approval before changes enter canonical documentation.

Whenever practical, proposed documentation changes should occur through visible GitHub workflows rather than through undocumented local editing.

Git history should function as part of the project's research record.

AI or agent-generated changes should enter this same workflow. Agentic assistance does not bypass normal review, attribution, version control, or approval processes.

### 10. CHI Organization Integration

Kazi will examine how the Self-Aware Room repository relates to the larger `CHI-CityTech` GitHub organization.

This work may include:

- identifying dependencies between SAR and other CHI repositories;
- distinguishing project-specific documentation from material that belongs at the CHI or meta-project level;
- establishing appropriate cross-repository references;
- reducing unnecessary duplication;
- identifying shared standards that should eventually migrate upward from SAR into broader CHI infrastructure;
- documenting how SAR research contributes to or depends upon CHI meta-projects.

Particular attention should be paid to maintaining SAR as a coherent project while avoiding its becoming an isolated technical silo within CHI.

Agentic workflows may also be investigated as a means of maintaining awareness of relationships across these repositories as the CHI GitHub organization grows.

### 11. Documentation Standards

Documentation produced or revised through this position should, where appropriate:

- distinguish normative specifications from explanatory material;
- distinguish active documents from archived or superseded versions;
- identify document status and version;
- use consistent terminology;
- connect explicitly to related specifications and issues;
- preserve provenance and decision history;
- remain understandable to contributors who did not participate in the original discussion;
- avoid unnecessary duplication;
- support future implementation and testing.

Where a specification remains unresolved, the documentation should identify the unresolved question rather than silently impose a solution.

AI-generated or AI-assisted documentation must be reviewed for technical accuracy and alignment with the current architecture before being accepted into canonical project documentation.

### 12. Initial Deliverables

Early deliverables are expected to include:

1. **SAR Repository Documentation Review**<br>
   A concise assessment identifying significant documentation gaps, inconsistencies, broken relationships, and areas requiring clarification.

2. **Research/Task Traceability Review**<br>
   Mapping of current computational tasks and active research activity to GitHub issues, specifications, experiments, and related work.

3. **Sensor UID Specification**<br>
   Development of a documented identity model defining the role and relationship of Sensor UID, asset identity, source identity, source-node identity, and SAR runtime object identity.

4. **Sensor Registry Refinement**<br>
   Review and refinement of the current sensor inventory/computational mapping structure so that sensor packages can be registered consistently.

5. **Streaming Profile Framework**<br>
   Clarification of the template and requirements for future modality-specific streaming profiles.

6. **Initial New Streaming Profile(s)**<br>
   Development or support of one or more additional streaming profiles based on current SAR sensor priorities.

7. **Repository Integration Recommendations**<br>
   Recommendations concerning links between SAR and the larger CHI GitHub organization, including possible shared documentation or standards.

8. **Agentic Workflow Experiments**<br>
   Identification and testing of selected AI-assisted or agentic workflows that could improve repository navigation, documentation maintenance, specification review, issue coordination, or related research tasks.

9. **Agentic Workflow Recommendations**<br>
   Documentation of successful and unsuccessful experiments, including recommendations concerning which workflows should be retained, modified, or avoided.

10. **Ongoing GitHub Documentation Maintenance**
    Pull requests, issue updates, indexes, cross-references, and canonical-document revisions generated through the course of the work.

### 13. Working Method

Work will be iterative rather than strictly sequential.

Kazi will regularly review ongoing technical and research activity with the supervisor and relevant SAR collaborators. New findings may alter priorities, particularly where repository review reveals missing specifications or where implementation work exposes weaknesses in an existing contract.

The expected working cycle is:

**Inspect → Identify Gap → Trace Relationships → Research → Propose → Document → Review → Integrate → Test → Reassess**

AI and agentic systems may participate in appropriate portions of this cycle, but consequential interpretation and architectural decisions remain subject to human review.

### 14. Scope Management

The full SAR documentation and computational architecture is substantially larger than can be resolved by a single Federal Work-Study appointment.

Priorities will therefore be selected according to:

- importance to active SAR development;
- dependencies blocking other researchers;
- architectural significance;
- suitability to Kazi's developing skills and interests;
- opportunities to test reusable documentation or agentic workflows;
- available Federal Work-Study hours.

Completion of the entire SAR documentation system is not an expectation of this appointment. Success will instead be measured by meaningful improvements to selected portions of the system and by the creation of reusable practices that allow subsequent contributors to continue the work.

### 15. Learning and Professional Development

Through this appointment, Kazi will gain experience with:

- professional GitHub workflows;
- technical documentation;
- systems architecture;
- API and interface contracts;
- sensor and streaming architectures;
- requirements analysis;
- specification writing;
- version control;
- research traceability;
- cross-repository dependency management;
- collaborative technical review;
- AI-assisted software and documentation workflows;
- agentic development methods;
- evaluation of automation and human-review boundaries;
- interdisciplinary research environments.

The position is intended to develop the ability not merely to describe a technical system, but to understand how documentation, architecture, implementation, testing, AI-assisted workflows, and research decisions operate as parts of the same evolving system.

### 16. Assessment

Progress will be assessed through regular review of GitHub activity and project deliverables.

Evaluation will consider:

- accuracy and clarity of documentation;
- ability to identify meaningful gaps and inconsistencies;
- quality of cross-references and traceability;
- adherence to existing SAR architecture and terminology;
- usefulness of proposed improvements;
- responsiveness to review and revision;
- consistency of GitHub workflow;
- thoughtful evaluation of agentic and AI-assisted methods;
- ability to distinguish tasks appropriate for automation from those requiring human judgment;
- ability to communicate unresolved questions rather than prematurely resolve them;
- contribution to the long-term maintainability of SAR and related CHI projects.

The central measure of success is whether another contributor can more readily understand, navigate, implement, test, and extend the SAR system because of the work completed during this appointment.