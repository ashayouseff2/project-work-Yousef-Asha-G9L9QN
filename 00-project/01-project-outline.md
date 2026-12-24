---
name: Yousef Asha
neptun: G9L9QN
id: PENDING-COURSE-APPROVAL
github: https://github.com/ashayouseff2/project-work-Yousef-Asha-G9L9QN
github_project:
---

# Machine Learning-Based Predictive Vehicle Monitoring

This project proposes a data-driven monitoring prototype that analyses selected vehicle telemetry signals and identifies unusual patterns that may deserve inspection. The system will use a reproducible dataset and a bounded monitoring scenario rather than attempting to diagnose every possible vehicle fault. A data-processing pipeline will prepare measurements, an anomaly-detection approach will identify deviations from expected behaviour, and a dashboard will present the relevant signals and warnings. The intended result is an experimental decision-support tool whose performance and limitations are measured and documented.

## Objectives
- **Primary objective:** Design and evaluate a prototype that detects unusual patterns in selected vehicle telemetry using a baseline method and a machine-learning anomaly-detection method.
- **Target users / stakeholders:** A vehicle owner, technician, or engineering student reviewing vehicle measurements; the primary academic stakeholder is the course supervisor.
- **Measurable success criteria:** The prototype can load the selected dataset, prepare the chosen signals, run the detection pipeline, display identified unusual intervals, and produce repeatable evaluation results. The evaluation reports detection performance where labels exist, false-alarm behaviour, and processing time.
- **Constraints:** Python-based implementation; a clearly bounded monitoring scenario; no claim of comprehensive mechanical diagnosis; no vehicle control; no safety-critical recommendations; no credentials or private vehicle data committed to the repository. Dataset availability and the independent-topic approval process are important dependencies.

## Scope
### In scope
- Selecting and documenting one vehicle-monitoring scenario and a limited set of telemetry signals.
- Loading recorded or simulated measurements from a documented dataset.
- Cleaning, validating, and preparing time-series measurements.
- Establishing a simple statistical baseline for anomaly detection.
- Implementing and evaluating one manageable machine-learning anomaly-detection method, initially considering Isolation Forest.
- Showing detected intervals, relevant signal values, and warning levels in a small dashboard.
- Comparing methods with reproducible experiments and documenting limitations.

### Out of scope
- Diagnosing all possible mechanical or electrical vehicle faults.
- Controlling a vehicle, changing ECU settings, or issuing instructions that affect vehicle operation.
- Requiring a live connection to a physical vehicle for the minimum viable prototype.
- Building a commercial predictive-maintenance platform or fleet-management service.
- Training a large deep-learning model or collecting a large proprietary dataset as a prerequisite.
- Treating synthetic anomalies as proof of real-world fault-detection performance.

## Notes
The first prototype should remain achievable with a documented dataset and a small number of signals. Model selection will follow an initial data inspection; the project should not assume that one algorithm is appropriate before the data characteristics are understood. If the selected dataset has no reliable fault labels, evaluation will clearly distinguish real labelled events from controlled synthetic anomalies. This outline is a proposal pending course approval; the project ID, supervisor, final data source, and exact monitoring scenario must be confirmed with course staff.
