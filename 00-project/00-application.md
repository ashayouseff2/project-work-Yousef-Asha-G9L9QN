---
name: Yousef Asha
neptun: G9L9QN
id: PENDING-COURSE-APPROVAL
---
# Machine Learning-Based Predictive Vehicle Monitoring

## My interpretation of the project
I would like to build a monitoring application that analyses vehicle telemetry and highlights unusual behaviour that could indicate a developing technical problem. The system would use recorded or simulated sensor measurements, learn what normal operation looks like for the selected signals, and identify measurements or combinations of measurements that deserve attention. The goal is not to claim that software can diagnose every possible vehicle fault. It is to provide an early-warning aid that makes unusual patterns easier to notice and investigate.

For a manageable first version, I would focus on a small number of measurable signals, such as engine or component temperature, vehicle speed, and selected sensor values available in the chosen dataset. The application would prepare the data, apply an anomaly-detection method, assign an understandable warning level, and show the relevant measurements to the user. A physical vehicle connection would be an optional extension, not a requirement for the first working version.

## Why I am a good fit for this project
I am interested in machine learning that is connected to a practical engineering problem. Vehicle monitoring is appealing because the model's output can be compared with measurable data, and because an unusual reading should be explainable rather than presented as an unexplained AI decision.

My work with the BFMC team has also made me more interested in vehicle systems, telemetry, sensors, and the software that connects them. That experience gives me a useful starting point for understanding the context of vehicle measurements. I want this thesis to be an independent, focused investigation into data-driven monitoring, rather than an extension that depends on the BFMC competition hardware.

## Relevant experience and background
I am a Computer Science Engineering student with experience in programming, databases, networking, and software development through university coursework and personal projects. In my current robotics work, I am becoming more familiar with vehicle platforms, sensor-related components, and the way software consumes measurements from embedded systems.

I would like to develop my practical skills in Python, data preparation, machine-learning methods, model evaluation, and presenting technical results. I understand that I still need to learn parts of the machine-learning workflow, so I would begin with a relatively simple baseline and improve it through experiments instead of starting with an unnecessarily complex model.

## Proposed approach
I would first define one monitoring scenario and select a dataset that contains the measurements needed for it. I would investigate what each signal represents, its units and sampling frequency, and whether the data includes labelled examples of faults or unusual operation. If suitable labelled examples are not available, I would document a controlled way of generating test anomalies and avoid presenting simulated events as real vehicle failures.

I would build a baseline using simple statistical limits, then compare it with a manageable anomaly-detection method such as Isolation Forest. The evaluation would consider how many known or injected anomalies are detected, how often normal measurements trigger warnings, and how quickly the method processes the data. I would also inspect individual examples to understand why a warning was produced.

After the data pipeline and model are tested, I would build a small dashboard that displays the selected signals, detected unusual intervals, warning levels, and a short explanation based on the measurements that contributed to the warning. The system would support human investigation; it would not control the vehicle or make safety-critical decisions.

## Initial plan
1. Choose one clearly bounded vehicle-monitoring scenario and identify the signals required.
2. Find and inspect a suitable public, recorded, or realistically simulated dataset.
3. Document the signal meanings, units, sampling frequency, and limitations of the data.
4. Clean and prepare the measurements and define a reproducible train/test evaluation setup.
5. Implement a simple statistical baseline for detecting unusual measurements.
6. Implement and evaluate one manageable machine-learning anomaly-detection method.
7. Compare detection results, false alarms, and processing time on the same test data.
8. Build a small dashboard for measurements, warning intervals, and model output.
9. Test the complete prototype and document its limits and possible next steps.

## Additional information
I plan to keep the implementation modular and maintain it in Git from the beginning. The first milestone will be a reproducible experiment using a dataset, not a live connection to a vehicle. If access to suitable sensors or a vehicle data interface becomes available, I may investigate it as an extension after the core results are stable.

This is an independent project idea. According to the course workflow, independent ideas require the same idea to be pursued as a TDK entry and explicit approval from course staff before they can be accepted for the course. The project ID and supervisor therefore remain pending and are not being represented as assigned or approved.
