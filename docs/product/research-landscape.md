# Research and reusable references

## Research status

The existing research inspected edge inference, object detection/tracking, civic incident reporting, emergency-management workflows, geospatial context brokers, map rendering, and public road-scene datasets. The summary below preserves observed fit, license, maturity, and limitations. It is a research map, not an architecture selection, procurement recommendation, or approval to adopt code.

Before reuse, recheck the exact repository revision/release, license file, dependency licenses, security advisories, maintenance, build/test state, and commercial distribution obligations. Dataset, image, map-tile, and API rights remain separate from software licenses.

## Open-source and codebase candidates

| Project | License recorded in research | Relevant capability | Maturity and limitation |
|---|---|---|---|
| [FixMyStreet](https://github.com/mysociety/fixmystreet) | AGPL-3.0-or-later | Geolocated public reports, category/location-based authority routing, report updates/subscriptions, and Open311 integration | Strong road/infrastructure incident workflow analogue, but starts with human reports—not vehicle sensors—and is not emergency CAD/dispatch |
| [OpenVINO](https://github.com/openvinotoolkit/openvino) | Apache-2.0 | Edge inference runtime, supported CPU/GPU/NPU device discovery, model loading, and asynchronous inference | Runtime only; not camera capture, incident taxonomy, road-damage model, or response workflow |
| [Sahana Eden](https://github.com/sahana/eden) | MIT | Active v6.3 emergency-management framework with event/incident, location, needs, requisition, resource, organization, team, and response-commitment models | Strong downstream response workflow reference; not vehicle sensing or a certified CAD/dispatch system |
| [Ushahidi Platform](https://github.com/ushahidi/platform) | AGPL-3.0 | Multi-channel incident collection, categorization/geolocation, GeoJSON, and notifications | Supports information collection and mapping; not certified police/EMS/fire dispatch |
| [FIWARE Orion-LD](https://github.com/FIWARE/context.Orion-LD) | AGPL-3.0 | NGSI-LD context broker with entity updates, geospatial matching, and change subscriptions/notifications | Infrastructure component, not an incident workflow or map UI; AGPL obligations require review |
| [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) | BSD-3-Clause | GeoJSON sources, vector tiles, clustering, heatmap layers, and GPU-accelerated map rendering | Map renderer only; tile-source terms, attribution, and underlying geospatial-data licenses remain separate |
| [MMDetection](https://github.com/open-mmlab/mmdetection) | Apache-2.0 | General object-detection framework and ByteTrack multi-object tracking configurations | Not road-damage-specific; inspected repository activity was stale relative to other candidates, so current maintenance must be rechecked |
| [RoadScanCV](https://github.com/Botkraker/RoadScanCV) | No root license found in inspected tree | Road-damage research prototype | No code reuse without explicit permission; early research code is not production evidence |

No inspected candidate provides the complete vehicle-camera-to-response chain: synchronized camera/GPS/IMU capture, privacy protection, event recognition, road-segment matching, multi-vehicle duplicate fusion, human verification, jurisdiction/agency routing, acknowledgement, dispatch integration, and measured closure.

No component, framework, or platform is selected by this document. License and maturity findings are point-in-time research, not a dependency decision.

## Dataset and evidence references

- **Cityscapes:** urban street-scene segmentation from selected European cities; non-commercial research use only.
- **BDD100K:** diverse driving video/image benchmark with weather, time, and road context; commercial terms require exact review.
- **RDD2022:** 47,420 images and 55,007 road-damage instances from six countries; canonical artifact is recorded CC BY 4.0, while a derived mirror reports CC BY-SA 4.0.
- **N-RDD2024 v5:** ten road-defect classes and a CC BY 4.0 artifact declaration; useful for pavement-defect evaluation, not event lifecycle or emergency priority.
- **Mapillary Vistas v2:** 25,000 street-scene images and dense labels; CC BY-NC-SA 4.0, so keep non-commercial unless separately licensed.
- **[CROWD](https://crowd-dataset.github.io/):** very large ordinary-driving corpus with automatic object detections/tracks; structured annotations are reported CC BY 4.0 and code MIT, but underlying YouTube videos are excluded and separately governed. Ordinary-driving pseudo-labels do not establish incident truth.
- **[CrowdRadar](https://doi.org/10.3389/fdata.2025.1440816):** mobile crowdsensing/edge-risk study with city, image, GPS, and traffic-record inputs; the paper is open, but data are request-only and upstream city/map rights remain separate.
- **UFO:** satellite flood/water masks from 14 events; useful for remote-sensing research, not mobile-camera or real-time flood alerts.

No raw video/image dataset, city sample, or provider data was downloaded. Public benchmarks do not prove local incident prevalence, detection performance, geolocation accuracy, or response outcomes.

## Capability gaps to validate

- Vehicle camera capture and GPS/time synchronization.
- Road-segment and direction matching with location uncertainty.
- Incident-specific labels and human-confirmed outcomes.
- Duplicate fusion across vehicles, routes, and time.
- Privacy redaction and lawful purpose/retention.
- Human verification, authority routing, acknowledgement, and closure.
- Edge hardware/latency/thermal/network feasibility.
- City/fleet access, procurement, and emergency-agency integration.

These are product discovery gaps, not a selected build-versus-adopt plan or architecture.
