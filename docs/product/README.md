# MobileSensingMesh product documentation

This directory records the mobile urban-sensing concept, its product and privacy boundaries, incident/location/evidence semantics, data readiness, research references, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Product overview](overview.md) — urban incident problem, intended stakeholders, source-level concept, candidate first workflow, and unvalidated B2G/B2B hypotheses.
- [Product scope and boundaries](scope.md) — candidate sensing and incident-intelligence capabilities, explicit exclusions, and human authority.
- [Incident, location, privacy, and evidence requirements](incident-and-evidence.md) — capture provenance, GPS/time, road-segment matching, event labels, duplicate groups, verification, privacy, and response lifecycle.
- [Data readiness and access requirements](data-readiness.md) — first-party city/fleet data dependencies, public benchmark limits, dataset rights, privacy, and access gates.
- [Research and reusable references](research-landscape.md) — public datasets, edge inference, civic incident workflows, context brokers, map rendering, and license/maturity caveats.
- [Competitive landscape](competitive-landscape.md) — directional comparison with StreetLight Data, Esri ArcGIS, TomTom, and vehicle-based road-condition services.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence required before the city, fleet, event, data, privacy, and operating model can be validated.

## Current status

MobileSensingMesh remains **DEFER**. The data research supports a conditional path for a one-city, one-vehicle-type, one-incident-class, read-only, human-reviewed evaluation only after fleet/city authorization, lawful data access, privacy review, and independently confirmed outcomes. No city, fleet, pilot, data agreement, or response partner is confirmed.

No detection accuracy, geolocation precision, citywide coverage, emergency-response improvement, safety outcome, customer commitment, or commercial traction is claimed. Repository existence and documentation do not authorize implementation or operational use.

## Documentation principles

- Treat street imagery, faces, plates, homes, passengers, vehicle identifiers, GPS traces, route history, and incident locations as sensitive.
- Preserve camera/device, vehicle/fleet authorization, timestamp/timezone, GPS accuracy, direction, speed, camera orientation/calibration, and source provenance.
- Distinguish an observation, model hypothesis, duplicate cluster, independently confirmed incident, severity, dispatch priority, and closed response.
- Severity is not model confidence; dispatch priority belongs to the authorized receiving organization.
- Public road-scene datasets and automatic detections are not municipal incident ground truth.
- Missing/stale GPS, blocked cameras, glare, network gaps, and conflicting observations must remain UNKNOWN/REVIEW.
- Avoid identity tracking, biometric identification, passenger capture, and secondary use for enforcement or worker productivity.
- Human verification remains required before an incident becomes an operational alert or response decision.
- Treat dataset rights separately from software licenses and API terms.
- Do not introduce architecture, API, schema, provider, deployment, or implementation decisions through product documentation.
