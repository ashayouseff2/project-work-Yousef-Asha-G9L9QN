---
project_outline: "[[00-project/01-project-outline]]"
---

> This is the second mandatory semester-1 presentation. It presents the specification, the initial technical proposal, and the implementation plan for semester 2. It must use the course-standard Presented Markdown (PRMD) format.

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

## Specification summary

The prototype will load vehicle telemetry from a documented dataset, validate and prepare a limited set of signals, and run two detection approaches: a simple statistical baseline and one machine-learning anomaly detector. The system will present unusual observations or intervals in a dashboard and preserve enough experiment metadata to reproduce the analysis.

A warning means that the measurement pattern differs from the learned or configured reference. It is not a confirmed mechanical diagnosis. If the dataset does not contain reliable fault labels, the evaluation will not report invented precision, recall, or real-world fault-detection accuracy.

## Main user journeys and requirements

1. **Import and validate:** The user loads a dataset; the system checks the required columns and reports invalid or missing measurements.
2. **Prepare measurements:** The system orders observations by time, applies the documented preprocessing rules, and records the configuration.
3. **Run baseline and ML analysis:** The user starts an experiment; both methods analyse the designated observations and record flags or anomaly scores.
4. **Review warnings:** The user selects an interval and inspects the original signal values, timestamp, method, score or threshold, and nearby context.
5. **Compare results:** The system compares both methods on the same evaluation observations and uses labelled metrics only when valid labels exist.
6. **Export a report:** The user exports a result summary containing the dataset reference, configuration, and evaluation outcomes.

Core requirements include reproducible preprocessing, prevention of training/test leakage, clear handling of missing values, understandable warnings, and accurate distinction between anomaly scores and probabilities.

## Initial technical proposal

The implementation will be separated into four parts:

- **Data layer:** Python code for loading, validating, cleaning, and preparing time-series measurements.
- **Detection layer:** A statistical threshold baseline and a scikit-learn anomaly-detection implementation, initially considering Isolation Forest.
- **Evaluation layer:** A repeatable time-based split, experiment metadata, and metrics supported by the available reference labels.
- **Presentation layer:** A lightweight dashboard, initially considering Streamlit and Plotly, for signals, warning intervals, and comparison results.

```mermaid
flowchart LR
  D[Telemetry dataset] --> V[Validation]
  V --> P[Preprocessing]
  P --> S[Statistical baseline]
  P --> M[ML detector]
  S --> C[Evaluation and comparison]
  M --> C
  C --> R[Results and metadata]
  R --> U[Dashboard]
```

The candidate tools are Python, pandas, NumPy, scikit-learn, Streamlit, Plotly, and pytest. The final choice will be confirmed after checking the dataset size and structure. A live vehicle connection is not part of the minimum viable scope.

## Semester-2 implementation plan

1. Confirm approval, the monitoring scenario, and the dataset licence.
2. Implement dataset loading, schema checks, and data-quality reporting.
3. Implement preprocessing with documented handling of missing and invalid observations.
4. Build a statistical baseline and test it on deterministic examples.
5. Implement the selected machine-learning detector and record its configuration.
6. Define a time-aware evaluation setup that avoids data leakage.
7. Compare the methods and analyse false alarms and missed events where reference labels permit.
8. Build the dashboard for signals, warnings, and experiment comparison.
9. Add exportable experiment summaries and automated tests.
10. Document findings, dataset limitations, and future work.

## Open risks and next steps

| Risk | Planned response |
| --- | --- |
| A suitable labelled vehicle dataset may not be available. | Review candidate datasets early; if labels are absent, use controlled synthetic anomalies only for limited pipeline testing and state the evaluation limitation. |
| Different operating conditions may create false alarms. | Inspect normal data across available conditions and report false-alarm behaviour rather than hiding it. |
| Model scores may be misunderstood as probabilities. | Label outputs accurately and explain the method-specific meaning of each score. |
| Time-series leakage may inflate results. | Split observations chronologically where appropriate and fit preprocessing only on training data. |
| Live data integration may expand the scope. | Keep recorded data as the required input and consider hardware only after the core prototype works. |
| Independent-topic eligibility is not automatic. | Obtain explicit course-staff approval and confirm the TDK-entry condition before treating this topic as accepted. |

The immediate next step is to settle the approval question and verify the dataset before committing to a final model or implementation stack.
