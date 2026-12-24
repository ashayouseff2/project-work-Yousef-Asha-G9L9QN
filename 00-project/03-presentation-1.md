---
project_outline: "[[00-project/01-project-outline]]"
---

> This is the first mandatory semester-1 presentation. It introduces the project topic, problem, target users, planned scope, and initial user journeys. It must use the course-standard Presented Markdown (PRMD) format.

<!-- 5xl -->
# Machine Learning-Based Predictive Vehicle Monitoring

Author: Yousef Asha  
Neptun: G9L9QN  
Supervisor: To be confirmed  
Project ID: Pending course approval  

---

<!-- 2xl -->
[prmd.atom-forge.eu/docs](https://prmd.atom-forge.eu/docs)

---

## Problem

Vehicle telemetry can contain patterns that are difficult to notice by looking at individual measurements. A temperature value, speed reading, or sensor measurement may appear acceptable on its own while a change over time or a combination of signals deserves attention. A small monitoring tool could help a user locate unusual intervals and inspect the measurements behind them.

The project will investigate whether a simple statistical baseline and a machine-learning anomaly-detection method can identify unusual behaviour in a selected vehicle dataset. The system will not claim to diagnose a specific mechanical failure. It will highlight patterns for further review and measure how reliable those warnings are on the available data.

## Target users

- **Primary user:** A student or analyst who wants to inspect vehicle telemetry and experiment with anomaly-detection methods.
- **Secondary reviewer:** A technician or supervisor who wants to see the measurements and method behind a warning.
- **Academic stakeholder:** The course supervisor, who evaluates the technical approach, implementation, and experimental results.

The first version is a single-user prototype and does not include user accounts or a fleet-management workflow.

## Planned scope

The minimum viable version will:
- Load a documented recorded or simulated telemetry dataset.
- Validate timestamps, selected signals, and common data-quality problems.
- Prepare a limited set of measurements for analysis.
- Run a configurable statistical baseline.
- Run one manageable machine-learning anomaly-detection method.
- Display signals and detected intervals in a dashboard.
- Compare methods on the same evaluation observations and report limitations.

The first version will not control a vehicle, require live vehicle hardware, or claim to diagnose all possible faults. Any synthetic anomalies used for testing will be clearly identified as synthetic.

## Initial user journeys

### Load and inspect data
The user selects a supported dataset. The application checks the required columns, shows a sample of the measurements, and reports missing or invalid values before analysis begins.

### Run an analysis
The user selects the signals and a saved experiment configuration. The application prepares the observations, runs the baseline and the selected machine-learning method, and records the results.

### Investigate a warning
The user selects a flagged point or interval on a time-series chart. The application shows the original signal values, timestamp, detection method, and nearby measurements so the warning can be understood in context.

### Compare the methods
The user opens the comparison view. The application shows results from both methods on the same evaluation data and calculates classification metrics only when reliable reference labels are available.

## Next steps

1. Confirm the independent-topic and TDK approval requirements with course staff.
2. Select a bounded monitoring scenario and investigate suitable datasets.
3. Document the signals, units, data licence, and available labels.
4. Build a small data-inspection and validation prototype.
5. Establish the baseline experiment before selecting or tuning the ML method.
