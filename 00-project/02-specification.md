---
project_outline: "[[00-project/01-project-outline]]"
---

# Machine Learning-Based Predictive Vehicle Monitoring

## 1. Actors and permissions

| Role | Needs | Responsibility / access |
| --- | --- | --- |
| Analyst / student | Inspect telemetry and evaluate unusual behaviour | Imports an approved dataset, selects the supported signals, runs analysis, reviews warnings, and exports or records evaluation results |
| Reviewer (technician or supervisor) | Understand why a measurement was flagged | Reviews displayed measurements and warning context; does not treat the prototype as an automatic diagnosis |

The first version is a single-user academic prototype. It does not require user accounts or role-based access control. The dataset must be suitable for academic use and must not contain private or identifying information unless its use is explicitly authorised.

## 2. Use cases / user stories

### Load and inspect a telemetry dataset
- **Actor:** Analyst / student
- **Precondition:** A dataset in a supported file format is available and its use is permitted.
- **Main flow:**
  1. The user opens the application and selects a dataset.
  2. The system validates the file structure and required columns.
  3. The system reads the measurements and identifies the time and signal fields configured for the selected scenario.
  4. The system reports missing values, invalid rows, duplicate timestamps, and other data-quality issues.
  5. The system displays a preview and basic summary statistics.
- **Alternative / error flows:** An unsupported format, missing required column, or unreadable file produces a clear error. The system does not silently replace missing or invalid measurements with invented values.
- **Postcondition:** A valid dataset is available for preprocessing, or the user receives an actionable validation message.

### Prepare measurements for analysis
- **Actor:** Analyst / student
- **Precondition:** A dataset has been loaded successfully.
- **Main flow:**
  1. The system converts configured timestamps and numeric signals into a consistent internal representation.
  2. The system orders observations by time.
  3. The system identifies missing and non-numeric values.
  4. The user selects or confirms the documented handling strategy for incomplete observations.
  5. The system prepares the features required by the baseline and machine-learning methods.
  6. The system records the preprocessing configuration so the experiment can be repeated.
- **Alternative / error flows:** If a required signal cannot be converted or too much data is incomplete, the system stops the affected experiment and explains why.
- **Postcondition:** A prepared dataset and preprocessing summary are available for model execution.

### Establish a baseline
- **Actor:** Analyst / student
- **Precondition:** Prepared data and the selected signals are available.
- **Main flow:**
  1. The user selects the baseline analysis.
  2. The system calculates the configured statistical reference for each selected signal.
  3. The system identifies observations outside the configured limits.
  4. The system records flagged timestamps, signal names, observed values, and the limit that was exceeded.
  5. The system displays the baseline results.
- **Alternative / error flows:** If a signal has insufficient valid observations or a constant/invalid reference that prevents meaningful calculation, the system reports the limitation instead of producing a misleading result.
- **Postcondition:** A reproducible baseline result is available for comparison.

### Run machine-learning anomaly detection
- **Actor:** Analyst / student
- **Precondition:** The dataset has been prepared and contains the features required by the selected model.
- **Main flow:**
  1. The user selects the configured anomaly-detection experiment.
  2. The system loads the saved experiment configuration.
  3. The system fits the model using the designated training data, where applicable.
  4. The system scores the observations in the test data.
  5. The system applies the documented decision threshold or contamination setting.
  6. The system stores the prediction, score, and experiment metadata.
  7. The system displays the detected unusual observations or intervals.
- **Alternative / error flows:** If the model cannot be fitted because of insufficient or invalid data, the experiment ends with an explanation. If the method produces an anomaly score rather than a calibrated probability, the interface labels it as a score and does not present it as a probability.
- **Postcondition:** Model predictions and experiment metadata are available for inspection and evaluation.

### Review a warning
- **Actor:** Analyst / student or reviewer
- **Precondition:** A baseline or model result contains at least one flagged observation or interval.
- **Main flow:**
  1. The user selects a warning from the results view.
  2. The system displays the timestamp or interval and the signal values involved.
  3. The system shows which configured rule or model result caused the warning.
  4. The system displays neighbouring observations to provide context.
  5. The reviewer interprets the warning and may record a note for the experiment.
- **Alternative / error flows:** If context measurements are unavailable, the interface says so. If a warning has no supported explanation beyond an anomaly score, the interface explicitly identifies that limitation.
- **Postcondition:** The warning can be reviewed with its source measurements and detection context.

### Evaluate and compare methods
- **Actor:** Analyst / student
- **Precondition:** Baseline and/or machine-learning results have been generated on a defined evaluation dataset.
- **Main flow:**
  1. The user selects the experiment results to compare.
  2. The system checks that the methods used the same evaluation observations.
  3. Where labels exist, the system calculates suitable classification metrics such as precision, recall, F1-score, and confusion-matrix counts.
  4. The system reports the number of flagged observations and false alarms where a valid reference label is available.
  5. The system records processing time and the relevant configuration.
  6. The system presents a comparison table and notes limitations of the evaluation data.
- **Alternative / error flows:** If reliable labels are unavailable, the system does not fabricate precision or recall. It reports descriptive counts and clearly labels any evaluation using injected anomalies as a controlled experiment.
- **Postcondition:** A repeatable comparison report is available.

### View the monitoring dashboard
- **Actor:** Analyst / student or reviewer
- **Precondition:** A dataset has been loaded and analysis results are available.
- **Main flow:**
  1. The system displays the selected telemetry signals over time.
  2. The system overlays baseline or model warnings on the timeline.
  3. The user selects a warning to inspect its details.
  4. The user can switch between the baseline and machine-learning results.
  5. The system displays the current dataset and experiment configuration.
- **Alternative / error flows:** If no analysis has been run, the dashboard shows the available data without warnings and explains that results are not yet available.
- **Postcondition:** The user can explore signals and identify where the methods detected unusual behaviour.

### Export experiment results
- **Actor:** Analyst / student
- **Precondition:** An experiment has completed successfully.
- **Main flow:**
  1. The user selects an export action.
  2. The system prepares a summary of the dataset, preprocessing settings, method configuration, and results.
  3. The system exports the supported result format.
  4. The system confirms the export location.
- **Alternative / error flows:** If the export cannot be written, the system reports the failure and preserves the in-application results.
- **Postcondition:** The experiment summary and predictions can be reviewed outside the application.

## 3. Functional requirements

| Requirement | Acceptance criteria | Priority |
| --- | --- | --- |
| The user can load a supported telemetry dataset. | Given a valid supported file, when the user selects it, then the system loads the records and displays a preview. | Must |
| The system validates required time and signal columns. | Given a dataset missing a configured required column, when validation runs, then the system identifies the missing column and does not start analysis. | Must |
| The system reports data-quality problems. | Given missing, non-numeric, duplicate, or out-of-order observations, when the dataset is inspected, then the system reports the detected issues. | Must |
| The system prepares measurements reproducibly. | Given a saved preprocessing configuration, when it is applied to the same dataset, then it produces the same prepared feature set. | Must |
| The system provides a statistical baseline. | Given valid prepared data and configured baseline limits, when baseline analysis runs, then flagged observations and the reason for each flag are recorded. | Must |
| The system implements one machine-learning anomaly-detection method. | Given valid training data and model settings, when the model runs, then it produces an anomaly score or prediction for each evaluation observation. | Must |
| The system prevents data leakage between training and evaluation. | Given time-ordered observations, when the experiment is split, then evaluation observations are not used to fit preprocessing statistics or the model. | Must |
| The system shows the difference between a score and a probability. | Given a model that returns anomaly scores, when results are displayed, then the interface labels them as scores and does not describe them as calibrated probabilities. | Must |
| The user can inspect an individual warning. | Given a flagged observation, when the user opens it, then timestamp, signal values, detection method, and available context are displayed. | Must |
| The system compares methods on the same evaluation data. | Given baseline and model results, when comparison is requested, then the system verifies that they refer to the same evaluation observations. | Must |
| The system calculates classification metrics only when valid labels exist. | Given reference labels, when evaluation runs, then precision, recall, F1-score, and confusion-matrix counts are calculated from those labels. | Must |
| The system avoids unsupported performance claims when labels are absent. | Given an unlabelled dataset, when evaluation runs, then the report does not invent precision, recall, or fault-detection accuracy. | Must |
| The dashboard visualises selected signals and warning intervals. | Given analysis results, when the dashboard opens, then time-series measurements and the detected intervals are visible. | Must |
| The user can export experiment results. | Given a completed experiment, when export is selected, then the system creates a readable result file containing method and configuration metadata. | Should |
| The user can save a note about a warning. | Given a displayed warning, when the user enters a note, then the note is associated with that experiment result. | Could |

Priority: **Must** = required for the minimum viable prototype; **Should** = important if time permits; **Could** = optional extension.

## 4. Business rules and constraints

| Rule or constraint | Rationale |
| --- | --- |
| The prototype analyses only the signals defined for the selected monitoring scenario. | Prevents the project from becoming an unbounded attempt to diagnose every possible fault. |
| A detected anomaly is an unusual pattern, not proof of a mechanical failure. | Anomaly detection alone cannot establish the physical cause of a measurement. |
| Synthetic anomalies must be identified as synthetic in the dataset and evaluation report. | Prevents controlled test data from being presented as real vehicle fault evidence. |
| Training and evaluation observations must be separated before model fitting. | Avoids optimistic results caused by evaluation-data leakage. |
| Preprocessing and model settings must be recorded with each experiment. | Makes comparisons reproducible. |
| Missing and invalid measurements must be reported and handled according to a documented strategy. | Prevents silent data changes from affecting the results. |
| If an anomaly score is not calibrated, it must not be displayed as a probability. | Keeps the interpretation of model output accurate. |
| The prototype must not issue vehicle-control commands or safety-critical instructions. | Keeps the system within an academic monitoring and decision-support role. |
| Only datasets that may be used for the project can be included or redistributed. | Respects dataset licences, privacy, and data ownership. |

## 5. User interface and workflow

The initial interface will have a dataset-selection and validation view, an experiment configuration view, and a results dashboard. The dataset view will show the imported file, detected columns, and data-quality warnings. The experiment view will let the user select the configured signals, preprocessing options, baseline method, and anomaly-detection settings without exposing unnecessary machine-learning terminology.

The results dashboard will show time-series charts with flagged observations or intervals. Selecting a warning will open a detail panel containing the measured values, the method that flagged it, the relevant threshold or anomaly score, and nearby observations. A comparison view will show baseline and model results on the same evaluation set. The interface will make clear that the result is an alert for further inspection, not a confirmed diagnosis.

## 6. Non-functional requirements

| Requirement | How it will be verified |
| --- | --- |
| The same saved experiment configuration produces repeatable preprocessing and result records on the same software and data version. | Run the experiment more than once and compare prepared data, configuration metadata, and outputs; document any estimator randomness and fixed seed. |
| The application gives understandable feedback for invalid files and missing signals. | Test representative invalid datasets and inspect the displayed validation messages. |
| The system records dataset identity, preprocessing configuration, model settings, and evaluation split. | Inspect the experiment summary and exported report. |
| Evaluation avoids training/test leakage. | Review the pipeline and test that preprocessing is fitted only on training observations. |
| The dashboard remains usable on the selected representative dataset. | Measure load and interaction time and document the dataset size and test environment. |
| The system does not silently convert missing or invalid values into valid measurements. | Test with deliberately incomplete and malformed sample records. |
| The prototype does not expose private input data through logs or repository commits. | Review logging behaviour and inspect committed files for data or credentials. |
| The results are interpretable enough for a reviewer to trace a warning to its source measurements. | Select representative alerts and verify the displayed timestamp, values, method, and context. |

## 7. Open questions and risks

| Question / risk | Impact | Owner | Resolution / decision |
| --- | --- | --- | --- |
| Which dataset contains suitable vehicle telemetry for the chosen scenario? | Determines the available signals and evaluation quality | Student | Compare candidate datasets, their licences, documentation, labels, and signal coverage before fixing the scope. |
| Are trustworthy fault or anomaly labels available? | Affects which metrics can be reported | Student | Prefer labelled data; otherwise use controlled injected anomalies and clearly limit the claims. |
| Which signals are meaningful together for the selected monitoring task? | Affects feature design and model performance | Student | Start with a small documented signal set and justify each selected feature. |
| How should time-based observations be split for evaluation? | Poor splitting can cause leakage and overstate performance | Student | Use a chronological split where appropriate and fit preprocessing only on training data. |
| Could the model produce too many false alarms? | Reduces practical usefulness | Student | Measure false alarms on normal observations and discuss threshold trade-offs. |
| Does the selected dataset represent real operating conditions? | Limits generalisation to other vehicles or conditions | Student | Document the dataset's origin and avoid claims beyond its coverage. |
| Can live vehicle data be accessed safely and reliably? | Could increase integration effort and scope | Student | Treat live data as optional; complete the prototype on recorded data first. |
| Is the independent topic eligible for the course? | The work cannot be treated as an assigned course project without approval | Student / course staff | Confirm the TDK-entry requirement and obtain explicit written course-staff approval before treating the proposal as accepted. |

## 8. Initial technical specification proposal

### Proposed solution
The proposed prototype will use a Python data pipeline to load and validate telemetry, prepare a time-ordered feature set, run a baseline detector and a machine-learning detector, and store the resulting scores and flags with experiment metadata. A lightweight dashboard will visualise the input signals and detection results. The initial design separates data preparation, detection methods, evaluation, and visualisation so that methods can be compared without changing the input data or interface.

### Technology direction

| Area | Candidate technology / approach | Reason for consideration | Open question / risk |
| --- | --- | --- | --- |
| Programming language | Python | Broad support for data processing, experimentation, and machine learning | Keep dependencies limited and versions documented. |
| Data processing | pandas and NumPy | Suitable for tabular and time-series preparation | Memory use must be checked against the selected dataset. |
| Baseline method | Configurable statistical limits | Simple reference point that is easy to explain | Fixed limits may not capture changing operating conditions. |
| Machine learning | scikit-learn Isolation Forest as the first candidate | Provides a manageable unsupervised anomaly-detection baseline | Suitability depends on signal quality, feature scaling, and data distribution. |
| Visualisation | Streamlit with Plotly as initial candidates | Allows a small interactive dashboard without a large frontend implementation | Confirm chart performance on representative data. |
| Experiment records | CSV/JSON reports and versioned configuration files | Lightweight and easy to inspect | Avoid committing raw personal or restricted datasets. |
| Testing | pytest | Supports tests for preprocessing, detector interfaces, and evaluation logic | Create deterministic test fixtures and fixed random seeds where possible. |

### Initial architecture sketch

```mermaid
flowchart LR
  D[Recorded or simulated telemetry] --> V[Data validation]
  V --> P[Preprocessing and feature preparation]
  P --> B[Statistical baseline]
  P --> M[ML anomaly detector]
  B --> E[Evaluation and comparison]
  M --> E
  E --> R[Experiment results]
  R --> UI[Monitoring dashboard]
```

### Feasibility and technical risks

| Risk / assumption | Validation planned for semester 2 | Fallback approach |
| --- | --- | --- |
| A usable dataset can be found with documented signals. | Inspect candidate datasets, licences, signal units, and labels before implementation. | Narrow the scenario or use a clearly identified simulated dataset for pipeline testing. |
| A baseline and an ML detector can be compared fairly. | Use the same prepared observations and documented split for both methods. | Report separate descriptive results if a common evaluation is not possible. |
| The chosen features contain useful information about unusual behaviour. | Explore signal distributions, correlations, and representative events before model tuning. | Reduce the signal set and focus on a simpler single-signal detection task. |
| The evaluation labels support meaningful metrics. | Verify label definitions and correspondence with timestamps before calculating classification metrics. | Report unlabelled anomaly counts and controlled synthetic tests without claiming real fault-detection accuracy. |
| Dashboard charts remain usable for the selected dataset size. | Prototype a chart with representative data volume. | Aggregate or downsample only for display while keeping analysis on the documented data. |
| Hardware integration may take more time than expected. | Keep the core pipeline independent from live hardware. | Use recorded data throughout the minimum viable prototype. |
