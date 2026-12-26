# Product discovery questions

These questions identify evidence needed to validate MobileSensingMesh. They intentionally do not prescribe a camera, edge device, sensor, protocol, API, schema, package, service, provider, architecture, model, or implementation.

## City, fleet, and buyer

1. Which city, municipality, district, and accountable city department has the clearest recurring incident-awareness problem?
2. Who is the economic buyer, daily user, accountable product owner, fleet owner, privacy controller, and receiving agency?
3. Which vehicle type is the first candidate: taxi, bus, municipal-service vehicle, ambulance, or another operational fleet?
4. Which single incident class is the first candidate: road damage, flooding, or traffic incident?
5. What existing fixed cameras, citizen-report channels, GIS, traffic-management, road-maintenance, and emergency-management systems are in use?
6. What evidence would show that a new mobile sensing layer is needed rather than an extension of existing GIS or mobility platforms?

## Capture and location evidence

7. Which cameras and sensors are already authorized and available on the selected vehicles?
8. How are capture timestamps, timezone, GPS accuracy, speed, direction, camera orientation, calibration, and sensor health recorded?
9. Are frames, short clips, or derived observations permitted, and what is the minimum data needed for the selected event class?
10. What road-network source and version are authoritative for road-segment and carriageway matching?
11. How should low-accuracy GPS, map-matching uncertainty, camera obstruction, glare, rain, night conditions, and network gaps be represented?
12. How are repeated passes, adjacent frames, and multi-vehicle observations grouped into one potential event?

## Incident taxonomy and confirmation

13. What exactly constitutes a road defect, obstruction, crash, flood observation, fire, or other selected event?
14. Who confirms or rejects a candidate incident, and what authoritative record supplies ground truth?
15. How are severity, urgency, and dispatch priority defined by the receiving organization?
16. How are model confidence, location uncertainty, event novelty, persistence, and duplicate evidence displayed separately?
17. Who can correct, split, merge, appeal, or close an incident record?
18. What alert acknowledgement, assignment, response, repair, and closure fields can the city lawfully share?

## Privacy, legal, and security

19. Who is the data controller for vehicle imagery and location traces?
20. What lawful basis, notice/consent, fleet agreement, public-space video, and privacy-impact requirements apply?
21. What redaction is required for faces, plates, homes, passengers, bystanders, and sensitive locations?
22. What retention, deletion, correction, revocation, access logging, cross-border hosting, and onward-sharing rules apply?
23. Is model training permitted on the collected imagery and derived labels, or only inference for a bounded purpose?
24. Which uses are prohibited, including biometric identification, identity tracking, driver scoring, enforcement, or unrelated secondary use?

## Evaluation and operations

25. What event-level precision/recall and false-alert burden are acceptable for the first incident class?
26. What location error, duplicate rate, detection delay, confirmation rate, and missed-critical-event rate matter operationally?
27. How will evaluation hold out vehicles, cameras, routes, road segments, sessions, districts, cities, and time periods?
28. What is the current baseline from fixed cameras, citizen reports, and municipal work orders?
29. How will incremental coverage and end-to-end time-to-confirmation/acknowledgement be measured?
30. Who is responsible for review capacity, escalation, response, and incident closure?
31. What happens when GPS is stale, camera data is missing, network upload fails, or observations conflict?

## Commercial and readiness evidence

32. Is the first buyer the municipality, fleet owner, transport operator, infrastructure company, or emergency-response organization?
33. What is the fleet participation model, installation responsibility, incentive, support, and vehicle downtime impact?
34. Does the city already procure GIS, mobility analytics, road surveys, or emergency-management services that cover the need?
35. What B2G/B2B procurement, pricing, hosting, local support, and service-level evidence exists?
36. What evidence would justify changing the current DEFER status or authorizing a bounded pilot?
