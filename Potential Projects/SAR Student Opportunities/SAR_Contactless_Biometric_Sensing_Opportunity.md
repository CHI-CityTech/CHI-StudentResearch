# Contactless Biometric Sensing and Real-Time Cross-Modal Mapping

**Document type:** Reusable potential project opportunity
**Meta-project affiliation:** Self-Aware Room (SAR)
**SAR sub-project:** BABS (Bio-Aware Blended Spaces), for the biological-sensing and responsive-mapping focus
**Related meta-project candidates:** [BABS](https://github.com/CHI-CityTech/BABS) for biological sensing and sonification/mapping research; Blended Shadow Puppet Theatre or another approved SAR creative-mapping project
**Status:** Proposed — open for discussion
**Potential work locations:** SAR repository for sensor integration and computational work; BABS for approved biological-interaction and mapping research; CHI-StudentResearch for the agreed SoW and semester record
**Lead:** Unassigned
**Mentor:** To be confirmed

## Opportunity

How can the Self-Aware Room use existing, non-wearable sensors to observe a person's heartbeat, respiration, position, and movement, while preserving enough uncertainty and privacy to support useful but not misleading creative or computational mappings?

This opportunity investigates a contactless biometric sensing pipeline inside a 30-foot by 30-foot SAR environment. The proposed work could repurpose existing SAR hardware for local research and demonstration:

- TI IWR6843 mmWave radar for room-scale spatial tracking and focal radar-phase sensing
- Intel RealSense D405 for focal optical depth and camera-based remote photoplethysmography
- Bosch BNO055 9-DOF IMU for surface-mounted mechanical sensing
- ICS-43434 MEMS microphones for surface or ambient acoustic sensing
- ESP32 nodes and host software for acquisition, timestamps, data transport, and stream validation

Existing inventory and availability must be confirmed before the student and mentor adopt these devices. No additional sensor acquisition is assumed.

## Existing BABS framework

[Bio-Aware Blended Spaces (BABS)](https://github.com/CHI-CityTech/BABS) is a subset of the SAR workstream focused on physiological sensing and responsive mappings. BABS studies how biosignals can be transformed through defined mediation pathways into audiovisual, tactile, or environmental responses.

The room, sensors, and spatial infrastructure can provide a SAR implementation environment. A selected SoW could therefore contribute to both projects: BABS would own the biological mediation and mapping question, while SAR would own the room implementation and computational streaming path, and the Student Research repository would retain the agreed semester SoW.

Review the existing BABS [potential research project areas](https://github.com/CHI-CityTech/BABS/blob/main/proposals/babs_potential_research_projects.md) and [full initial proposal](https://github.com/CHI-CityTech/BABS/blob/main/proposals/Bio-Aware%20Blended%20Spaces%20full%20proposal.md) before proposing a scope. Where BABS already defines the proposed question or implementation, reuse that material rather than creating a parallel specification.

## Project question

Can the existing SAR infrastructure extract reproducible cardiac and respiratory observations, associate them with a spatial track, and map those observations into bounded, low-latency musical or visual feedback?

A feasible first contribution should be limited enough to distinguish a demonstrated measurement from an implementation claim. Candidate starter questions include:

- How reliably can one existing sensor detect a heartbeat or breathing cycle under controlled seating or standing conditions?
- Which signals remain usable as a person enters, exits, or moves within the focal zone?
- How should timestamp, source identity, confidence, missingness, and fallback states be represented?
- What mappings are technically possible without presenting a low-quality estimate as a clinical measurement?

## Candidate technical scope

The following architecture is a starting point for discussion, not an approved SAR specification:

1. **Spatial sensing:** use overhead or focal radar to establish zone occupancy and target position.
2. **Focal sensing:** compare or combine approved optical, radar, mechanical, or acoustic measurements in a controlled zone.
3. **Edge acquisition:** preserve synchronized timestamps and configured frame rates for raw and derived streams.
4. **Signal processing:** apply bounded filtering and peak detection, and distinguish a measured observation from unsupported inference.
5. **Cross-modal correlation:** associate streams only when source identity, timing, and uncertainty remain traceable.
6. **Creative mapping:** emit bounded OSC, MIDI, or other approved outputs to QLab, Max/MSP, Digital Performer, or a test-only implementation.
7. **Degraded-state handling:** reduce or remove discrete beat mappings when confidence, visibility, motion, or acoustic conditions do not support them.

The existing SAR Shared Streaming Contract and computational pipeline should be reviewed before adding a new sensor profile or output namespace. A biometric profile should not be treated as existing or approved until SAR maintainers verify it.

## Candidate deliverables

A student and mentor could agree on one or more of these outputs:

- A reproducible bench or focal-zone measurement procedure
- Raw and derived stream examples that include source identity, timestamps, units, and quality/confidence fields
- A sensor or cross-sensor characterization report
- A small acquisition and processing node
- Automated tests for valid, missing, noisy, and out-of-order samples
- A latency and repeatability report under one approved setup
- A reviewed fallback or degraded-state policy
- A reference OSC or creative-mapping example
- A handoff explaining hardware setup, limitations, safety constraints, and future work

Clinical, diagnostic, or wellness claims are outside this opportunity unless a separate approved study scope includes them.

## Candidate validation

A starter scope should use explicit acceptance criteria rather than the full set of numerical targets below. A proposed term-scale scope could investigate:

- synchronized ingest with a documented timestamp and jitter measurement
- repeatable beat or breath observation against an appropriate, approved reference
- end-to-end latency for the selected implementation
- BPM accuracy or error reporting against an approved reference, where the research question calls for it
- false-trigger or false-mapping behavior during entry, exit, motion, and degraded conditions
- recovery from missing frames and sensor outages
- traceability from each output mapping to a source stream and confidence state

Targets should be calibrated after the first baseline tests. An 8-week timeline is a candidate planning range, not a commitment, and may require a smaller semester-sized scope.

## Possible phases

### Phase 1: Characterize one sensor and baseline

Verify raw acquisition, timing, repeatability, and known limitations for an existing sensor. This could remain a bench project.

### Phase 2: Establish a focal test zone

Define a controlled position, mounting arrangement, reference measurements, and approved test conditions. Confirm whether room infrastructure can support the proposed mount and data rate.

### Phase 3: Add processing and an SAR stream

Implement and test one bounded feature extraction or cross-modal example using the reviewed SAR contracts. Preserve provenance and quality information.

### Phase 4: Demonstrate a degraded-state mapping

Produce a small OSC or creative-control demonstration that visibly distinguishes usable evidence, uncertain evidence, and unavailable data.

Not every phase belongs in one student term or in one SoW.

## Consent, privacy, and safety

This work involves people and potentially identifiable physiological observations. Before any human-subject testing:

- determine whether participant consent, institutional review, or another approval is required
- define the approved purpose, participant population, recording, retention, deletion, and access rules
- minimize collection and avoid unapproved recording of speech or faces
- publish no identifiable biometric records without explicit authorization
- verify safe mounting, electrical isolation, cable routing, illumination, and room operations
- explain that results are research observations, not medical determinations

## Relationship to existing work

This opportunity should begin from the existing SAR repository, sensor inventory, computational pipeline, streaming contract, and any approved sensor profiles. It may extend a student's environmental or sensing work, but it should not assume that a continuing student proposed or owns this biometric direction.

Jabber bin Kibria's existing environmental-sensing work is a possible source of continuity only if that scope is explicitly extended or agreed. It should not be assigned by proximity to SAR sensing.

## Next step

The student and mentor should first select one modality or one narrow research question. They should confirm hardware availability, test data, participant procedures, SAR contracts, and the academic or production setting before naming a student, duration, or deliverables.

When a student and mentor agree on scope, preserve this reusable opportunity and create a semester-specific SoW in CHI-StudentResearch. The SoW should:

- identify the student and accountable mentor
- link this brief and related SAR or project records
- name the approved implementation location
- state the semester scope and acceptance criteria
- identify human-subject and data-handling requirements
- link to Operations only for active milestones and coordination
