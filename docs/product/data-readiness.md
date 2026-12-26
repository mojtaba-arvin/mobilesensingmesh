# Data readiness and access requirements

## Current readiness

**Portfolio status: DEFER.** The data research supports a **conditional** path for a narrow, human-reviewed workflow using authorized vehicle camera frames, GPS/time, incident type, geolocation, severity, road/weather context, privacy masks, independent confirmation, and—where authorized—dispatch acknowledgement and closure.

No city, fleet, municipality, camera provider, customer dataset, emergency agency, response partner, provider agreement, or sample access has been supplied or tested. Confidence in public source mapping is higher than confidence in actual local-market availability.

## Primary first-party data path

A credible evaluation requires an authorized, joined set of:
- Fleet/vehicle/device authorization and pseudonymous vehicle identifiers.
- Camera/device metadata, calibration, orientation, capture time/timezone, GPS accuracy, speed, direction, and sensor health.
- Frames or short event clips with privacy-redaction status.
- Road network/segment, direction, city/area boundary, and map version.
- Weather/lighting and road-condition context where relevant.
- Incident taxonomy, candidate class, confidence, severity rubric, and duplicate grouping.
- Independently confirmed incident records, including verified location/time and reviewer/authority role.
- Municipal work orders, repair/closure, or emergency response acknowledgement only where the receiving organization authorizes access.
- Rights/consent/notice, purpose, permitted recipients, retention/deletion, and model-training permission.

The city/fleet and receiving-agency systems of record remain authoritative. A model detection, map marker, public dataset, or crowd-sourced report is not a substitute for an independently confirmed incident.

## Four access gates

| Gate | Current status | Evidence required |
|---|---|---|
| Discoverability | UNKNOWN | Named city, fleet owner, incident-class owner, and receiving organization |
| Technical accessibility | UNKNOWN | Authorized camera/frame export, GPS/time metadata, and representative sample |
| Legal/contractual permission | AGREEMENT REQUIRED | City/fleet controller approval, lawful purpose, privacy impact, DUA/DPA, notices/consent where required, and onward-sharing terms |
| Operational sustainability | UNKNOWN | Capture coverage, refresh cadence, network/offline behavior, fleet participation, reviewer capacity, and response/closure owner |

## Public datasets and their limits

| Source | Published scope | Access/rights recorded | Appropriate use and limitations |
|---|---|---|---|
| [Cityscapes](https://www.cityscapes-dataset.com/) | Urban street-scene imagery and pixel-level annotations from selected European cities | Non-commercial research; commercial use requires permission | Scene segmentation research only; not a local incident/dispatch dataset |
| [BDD100K](https://bdd-data.berkeley.edu/) | Large driving video/image benchmark with weather, time, road, and perception labels | Exact dataset terms and commercial rights must be checked; no sample accessed | Driving perception evaluation; not municipal incident dispatch or independently confirmed city events |
| [RDD2022](https://github.com/sekilab/RoadDamageDetector) | 47,420 road images from six countries and 55,007 damage instances across four classes | Canonical Figshare artifact recorded CC BY 4.0; a derived mirror reports CC BY-SA 4.0—use the canonical artifact and check source-image terms | Road-damage benchmark; not geotemporal work orders, repair completion, emergency priority, or local vehicle-camera validation |
| [N-RDD2024 v5](https://doi.org/10.17632/27c8pwsd6v.5) | Ten road-damage/defect classes including cracks, potholes, blurred crossings/lines, manholes, patching, and rutting | Artifact page declares CC BY 4.0; verify exact version and attribution | Broader pavement-defect benchmark; no incident onset, repair lifecycle, or emergency priority |
| [Mapillary Vistas v2](https://www.mapillary.com/dataset/vistas) | 25,000 street-level images, 124 semantic categories, and 100 instance-specific classes across diverse regions and conditions | CC BY-NC-SA 4.0; non-commercial research only | Urban scene/road-object segmentation reference; not commercially usable under those terms and not local municipal imagery |
| [CROWD](https://crowd-dataset.github.io/) | Live project site reports 35,570 hours of ordinary driving across 10,237 cities and 238 countries/territories; archived release reports different totals and automatic detections/tracks | Structured records/annotations reported CC BY 4.0 and code MIT; underlying YouTube videos are excluded and retain separate rights | Road-user distributions, ordinary-driving object detection/tracking, and context reference; deliberately excludes crashes/incident-focused clips and has pseudo-labels, not expert incident labels |
| [CrowdRadar mobile crowdsensing study](https://doi.org/10.3389/fdata.2025.1440816) | Xiamen study: 74,078 street-view images, 1,079 risky-behavior events, GPS for 1,304 trucks, and traffic-accident records | Article CC BY; data are request-only and upstream city/map data have separate rights | Edge/mobile crowdsensing analogue, not an openly reusable training corpus or emergency dispatch dataset |
| [Urban Flood Observations (UFO)](https://doi.org/10.5281/zenodo.23426661) | 215 PlanetScope chips (1024×1024, nominal 3 m) from 14 urban flood events, 2017–2021 | Catalog record declares CC BY 4.0; underlying PlanetScope imagery/provider rights must be checked | Satellite water-mask research; not mobile-camera or real-time flood alert data, and visible water is not necessarily floodwater |
| Customer-authorized municipal/fleet records | Not identified or supplied | AGREEMENT REQUIRED | Intended production route, conditional on city/fleet authorization and independently confirmed outcomes |

Public metadata is not the same as actual download access, data integrity, permission, or local representativeness. A paper's license does not automatically relicense underlying videos, map data, imagery, or upstream city records. Current public data does not support reliable live accident/fatality detection, citywide flood early warning, emergency-dispatch prioritization, incident-severity prediction, or a measured reduction in response time. A lower-consequence first evaluation—such as road-surface defect reporting or visible roadway obstruction—is the only pilot direction supported by the current research, and it still requires city/fleet authorization and human confirmation.

## Privacy, city authority, and legal gates

Before any real data access:
1. Identify the data controller, fleet owner, city owner, receiving agency, purpose, lawful basis, and permitted recipients.
2. Obtain written authorization for camera installation/collection, vehicle participation, public-space processing, GPS/time, and any onward sharing.
3. Complete a privacy impact assessment and local legal review for faces, plates, homes, passengers, bystanders, and sensitive activity.
4. Define data minimization, redaction, retention, deletion, correction, revocation, access logging, and incident response.
5. Confirm municipal procurement, emergency-agency, public-safety, law-enforcement, and cross-border processing requirements.
6. Confirm whether imagery/derived detections may be stored, used for model training, shared with partners, or retained after an incident closes.
7. Define how a person can report an incorrect event or request correction/removal where applicable.

Privacy research recommends evaluating edge processing and immediate face/plate masking before upload. This is a control to assess, not a selected architecture. Avoid continuous identity tracking, biometric identification, passenger capture, and secondary use for attendance, enforcement, or worker/driver productivity.

## Evidence not obtained

The research did not download raw video/image datasets, create accounts, request gated access, contact providers/authors, accept paid subscriptions or terms, obtain a city/fleet sample, sign a DUA/controller agreement, or obtain ethics/privacy approval. No vehicle, camera, city GIS, municipal API, police/EMS/fire dispatch system, or incident archive was connected. No model was trained or tested, and no operational alert or dispatch was made.

## Conditional acceptance path

A narrow evaluation may be considered only after one city, one vehicle type, and one incident class are selected; a fleet owner authorizes collection; a receiving team defines confirmation and closure; local legal/privacy review is complete; and a representative sample with route/time metadata and independently confirmed outcomes is available.

The evaluation must include normal driving, real incident examples, non-incidents, false positives, duplicates, low-quality GPS, camera obstruction, night/rain glare, network gaps, and correction/appeal cases. Use route/camera/vehicle/city/time-held-out evaluation. Synthetic fixtures can test parsing and event workflows; they cannot establish real-world detection accuracy or emergency-response benefit.
