# Incident, location, privacy, and evidence requirements

## Purpose

This document records domain-level evidence and governance requirements. It is not a camera specification, data schema, model design, API, architecture, privacy approval, or emergency-response procedure.

## Capture provenance

Every capture/observation must preserve:
- Pseudonymous vehicle/device ID and authorized fleet/controller.
- Camera model, orientation, calibration, firmware, and sensor health.
- Capture timestamp and timezone, upload/ingestion timestamp, GPS coordinates, GPS accuracy, speed, and direction.
- Source checksum or artifact identity and permitted purpose/authorization scope.
- Weather, lighting, road context, and other relevant capture conditions.
- Model/rule version and processing time if a derived observation is created.

Capture time, upload time, event time, confirmation time, alert time, and response time are distinct. A delayed upload must not be presented as a real-time observation.

## Observation and privacy semantics

Keep the raw observation distinct from a derived event hypothesis. Preserve:
- Frame or short event clip reference and its access scope.
- Whether face/plate or other identifying content was redacted.
- Redaction method/version and review status.
- Road segment/area, direction, location uncertainty, and time.
- Camera obstruction, blur, glare, rain/night conditions, and missing GPS.
- Whether the observation is authorized for model training, sharing, or onward disclosure.

Do not collect or retain more video than the approved purpose requires. Edge processing and immediate face/plate masking are privacy controls to evaluate, not a selected deployment architecture.

## Incident taxonomy and labels

Keep these concepts distinct:
- **Observation:** a captured frame/clip or sensor record.
- **Candidate event:** a model/rule hypothesis with class, confidence, location, time, and evidence.
- **Duplicate cluster:** multiple observations that may describe the same real-world event.
- **Confirmed incident:** an event independently confirmed by an authorized reviewer or authoritative city/agency record.
- **Severity:** an assessment of consequence/urgency under an approved rubric.
- **Dispatch priority:** an operational decision made by the receiving organization.
- **Response action:** the action taken by an authorized agency or city team.
- **Closure/outcome:** resolved, repaired, false report, duplicate, not confirmed, or another authority-defined state.

A road defect is a visible pavement condition, not automatically a safety emergency. An obstruction is a transient condition and requires persistence/location review. A crash requires independent event confirmation. Flood extent is visible water footprint, not water depth, flow, structural danger, or future inundation. A traffic-risk score is an area/time-level estimate, not proof about an individual. Severity and dispatch priority are not model confidence.

## Geolocation and road-segment matching

Preserve:
- Raw GPS and stated accuracy.
- Map/road-network source and version.
- Matched road segment, carriageway, direction, and matching confidence/uncertainty.
- Whether the location was corrected by a reviewer or authoritative city record.
- Coordinate reference and transformation details.

Do not silently snap an uncertain point to a road segment or present a low-accuracy GPS fix as an exact incident location. Repeated observations from multiple vehicles should remain traceable to their source captures and should not be counted as separate incidents without review.

## Duplicate and temporal grouping

A candidate duplicate group should retain:
- All contributing observation IDs and source vehicles/devices.
- Capture times, locations, road-segment/direction matches, and location uncertainty.
- Grouping rule/model version and similarity evidence.
- First/last observed time and persistence.
- Reviewer decision to merge, split, or keep separate.

A repeated pass over the same road defect is not necessarily a new defect. A cluster is not a confirmed incident until the relevant authority verifies it.

## Human confirmation and response lifecycle

For any operational alert, preserve:
- Reviewer/authority role and organization.
- Confirm/reject/correct decision, reason, verified location/time, duplicate linkage, severity rubric, and correction/appeal history.
- Receiving agency/team and permitted recipient.
- Alert ID and sent/received/acknowledged timestamps.
- Dispatch decision, assigned unit/team, arrival, action, repair or incident closure, outcome, and responsible authority where supplied by the organization.

The original product concept does not specify verification, acknowledgement, dispatch authority, or closure. These are research-derived controls required to prevent model output from becoming an unreviewed emergency instruction.

## Data rights and governance

Preserve:
- Data controller, fleet authorization, collection purpose, lawful basis, notices/consent where required, and permitted recipients.
- Retention/deletion, correction, revocation, cross-border processing, access logs, subprocessors, and model-training permission.
- Source-specific dataset/image restrictions and attribution.
- Privacy-impact and legal-review status.

An article's license does not automatically relicense underlying videos, map data, imagery, or third-party records.

## Evaluation requirements

- Split by entire vehicle, camera, route/road segment, capture session, city/district, and time. Keep adjacent frames and repeated traversals in the same partition.
- Report event-level precision/recall, false alerts per vehicle-hour and per road-kilometre, duplicate rate, geolocation error, detection delay, confirmation rate, missed-critical-event rate, calibration, and abstention. Report each event class separately.
- Measure end-to-end latency from event occurrence to confirmed alert and acknowledgement; upload time alone is not response time.
- Compare with fixed-camera coverage, citizen reports, and existing municipal work orders. Measure incremental coverage and verified operational improvement, not raw detection volume.
- Separate natural-prevalence data from staged/challenge incidents. Balanced benchmark samples do not establish rare-event recall.
- Treat missing/stale/low-accuracy GPS, camera obstruction, night/rain glare, network outage, and conflicting observations as UNKNOWN/REVIEW.
- A human municipal/agency operator confirms incident type, severity, and dispatch. No automatic police/EMS/fire dispatch, traffic-signal control, public accusation, or vehicle/driver scoring.

## Evidence boundary

No numeric acceptance threshold, camera specification, edge device, model, privacy architecture, retention period, dispatch protocol, or integration contract is selected here. A privacy impact assessment and local legal review are prerequisites before any public-space video collection.
