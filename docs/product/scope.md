# Product scope and boundaries

## Product boundary

MobileSensingMesh is a proposed mobile urban-sensing and incident-intelligence layer. It focuses on turning authorized vehicle/mobile observations into geographically grounded, reviewable city information. It is not a general GIS, fleet-management, traffic-navigation, surveillance, or emergency-dispatch system.

## Candidate capabilities

The following are discovery-level capabilities, not implementation commitments:

- **Mobile observation:** organize authorized camera and distributed sensor observations from vehicles already moving through the city.
- **Capture provenance:** preserve vehicle/device identity in pseudonymous form, fleet authorization, camera/sensor metadata, capture time, GPS accuracy, direction, speed, and source.
- **Urban event candidates:** identify candidate road damage, flooding, traffic incidents, blocked routes, fires, fallen trees, damaged urban equipment, unusual gatherings, and pedestrian hazards.
- **Geographic grounding:** associate an observation with coordinates, road segment, direction, time, and location uncertainty.
- **Duplicate grouping:** group repeated observations of the same potential event across vehicles and capture sessions.
- **Privacy controls:** record whether faces/plates and other identifying details were redacted before permitted sharing.
- **Human review:** allow authorized reviewers to confirm, reject, correct, classify, and assess candidate incidents.
- **Response visibility:** where an authorized organization supports it, record alert delivery, acknowledgement, dispatch decision, action, and closure status.

The source concept proposes image analysis, event detection, geolocation, prioritization, and alerts. Privacy masking, duplicate clustering, human verification, acknowledgement, dispatch decision, and closure are research-derived requirements, not proof of an existing integration.

## Candidate initial scope

The source proposes one city, one vehicle type, and one event type. Road damage, flooding, and traffic incidents are candidate alternatives; none is selected. The initial evaluation should remain bounded and read-only, with independent confirmation from the receiving city/agency.

## Conditional and deferred capabilities

These areas require further evidence and approval:
- Additional cities, fleets, vehicle types, and event classes.
- Broader environmental and infrastructure monitoring.
- City control-centre integration and cross-agency workflows.
- More extensive event prioritization and coverage analytics.
- Continuous or edge-based processing and model updates.
- Predictive risk, incident forecasting, or automated response support.

No conditional capability is authorized by this documentation.

## Explicit exclusions

- Facial recognition, biometric identification, license-plate recognition, identity resolution, or continuous person/vehicle tracking.
- Passenger capture or use of footage for attendance, enforcement, employee/driver productivity scoring, or unrelated secondary purposes.
- Public accusations, individual culpability scoring, or identifying a person as responsible for an incident.
- Automatic police, ambulance, or fire dispatch; automatic dispatch priority; or replacement of agency command procedures.
- Traffic-signal control, vehicle control, route commands, or autonomous action by a fleet.
- Safety certification, emergency-response guarantee, or a claim that a model can determine life-threatening severity.
- Treating model confidence as incident severity, dispatch priority, or proof of an incident.
- Replacing municipal GIS, road-asset management, public reporting, CAD/dispatch, or emergency-management systems of record.
- Treating ordinary driving pseudo-labels, staged incidents, or public benchmark data as confirmed local incident truth.

## Human authority

Authorized city/agency personnel retain control over:
- Incident confirmation, rejection, correction, and duplicate resolution.
- Severity, urgency, dispatch priority, and public communication.
- Assignment of police, EMS, fire, road-maintenance, or other response resources.
- Incident closure, repair status, and final operational outcome.
- Privacy, data-sharing, retention, and permitted recipients.

The product may present evidence and a candidate alert. It does not determine dispatch or initiate an emergency response.

## Privacy and trust boundaries

- Written fleet/city authorization and a defined lawful purpose are required before collection.
- Street imagery may capture faces, plates, homes, passengers, and sensitive activity.
- Data minimization, privacy-impact assessment, redaction, short purpose-bound retention, access controls, audit, and deletion propagation are prerequisites.
- Avoid continuous identity tracking, biometric identification, and unrelated secondary use.
- Cross-border processing, hosting, subcontractors, and onward sharing require explicit legal review.
- Missing/stale/low-accuracy GPS, blocked cameras, glare, network outages, and conflicting observations must remain UNKNOWN/REVIEW.

## Product status

The product remains **DEFER**. Repository existence and documentation do not authorize implementation, camera installation, public-space video collection, model training, municipal integration, or emergency-response operation.
