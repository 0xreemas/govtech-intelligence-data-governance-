
KPI & SLA Dictionary

Project: GovTech Intelligence & Data Governance Platform
Domain: Saudi Municipal Digital Services
Document Status: Initial Draft — Proposed KPI and SLA Framework
Last Updated: 5 December 2026

---

1. Purpose

This document defines the proposed Key Performance Indicators (KPIs) and Service Level Agreement (SLA) measurement framework for the GovTech Intelligence & Data Governance Platform.

It establishes standardized KPI definitions, calculation formulas, measurement rules, and proposed service-level targets.

The framework is designed to support:

- Monitoring municipal digital service performance.
- Evaluating service efficiency and completion outcomes.
- Identifying operational backlogs and delays.
- Measuring appointment and document verification outcomes.
- Monitoring data quality and reliability.
- Supporting evidence-based operational decisions.

All KPI and SLA definitions in this document are proposed for the project's simulated environment. They do not represent official government performance standards.

2. KPI Framework

The initial framework includes ten KPIs grouped into four categories.

Category| KPI
Service Performance| Service Volume
Service Performance| Completed Requests
Service Performance| Completion Rate
Processing Efficiency| Median Processing Time
SLA Monitoring| SLA Compliance Rate
Operational Monitoring| Backlog
Service Outcomes| Rejection Rate
Appointment Performance| Appointment Attendance Rate
Document Verification| Document Verification Success Rate
Data Governance| Data Quality Score

3. KPI Definitions and Calculation Rules

KPI 01 — Service Volume

Category: Service Performance

Definition:
The total number of unique service requests submitted during a selected reporting period.

Calculation Formula:

Service Volume = COUNT(DISTINCT Request_ID)

Measurement Rules:

- Count each unique Request_ID once.
- Use Submission_Date to determine the reporting period.
- Include requests regardless of their current status.
- Exclude duplicate or invalid request records identified during data validation.

Business Value:
Measures demand for municipal digital services and helps identify changes in service usage over time.

KPI 02 — Completed Requests

Category: Service Performance

Definition:
The total number of service requests that reached the final Completed status during a selected reporting period.

Calculation Formula:

Completed Requests = COUNT(DISTINCT Request_ID WHERE Current_Status = 'Completed')

Measurement Rules:

- Count only requests with a final Completed status.
- Use Completion_Date for reporting-period attribution.
- Do not count Rejected or Cancelled requests as completed.

Business Value:
Measures the volume of successfully completed service requests.

KPI 03 — Completion Rate Among Closed Requests

Category: Service Performance

Definition:
The percentage of closed service requests that were successfully completed rather than rejected or cancelled.

Calculation Formula:

Completion Rate (%) =

(Completed Requests / Total Closed Requests) × 100

Where:

Total Closed Requests = Completed + Rejected + Cancelled

Measurement Rules:

- Include only requests that reached a final outcome.
- Exclude requests that are still open or in progress.
- Use the final outcome recorded for each unique Request_ID.
- Interpret this KPI as the completion share among closed requests, not the percentage of all submitted requests.

Business Value:
Evaluates the proportion of closed requests that result in successful service completion.

KPI 04 — Median Processing Time

Category: Processing Efficiency

Definition:
The median elapsed time between request submission and successful completion.

Calculation Formula:

Processing Time (Hours) =

Completion_Date - Submission_Date

Median Processing Time = MEDIAN(Processing Time in Hours)

Measurement Rules:
- Include only requests with Completed status.
- Require valid Submission_Date and Completion_Date values.
- Calculate elapsed calendar hours, not business hours.
- Exclude incomplete, invalid, or negative time intervals.
- Report the median rather than the average to reduce the influence of unusually long processing times.

Business Value:
Measures service processing efficiency and helps identify services experiencing delays.

KPI 05 — SLA Compliance Rate

Category: SLA Monitoring

Definition:
The percentage of completed service requests processed within their assigned proposed SLA target.

Calculation Formula:

SLA Compliance Rate (%) =

(Completed Requests Within SLA / Eligible Completed Requests) × 100

Where:

Eligible Completed Requests are completed requests with valid submission and completion timestamps and an assigned SLA target.

A request is considered compliant when:

Processing Time (Hours) <= Target_SLA_Hours

Measurement Rules:

- Compare elapsed calendar hours against the assigned service target.
- Use the target associated with the relevant service.
- Include only eligible completed requests in the denominator.
- Exclude requests with missing or invalid timestamps or missing SLA targets.
- Open requests are not included in this initial compliance-rate calculation.
- Overdue open requests may be monitored through a separate future KPI.

Business Value:
Evaluates whether services meet their proposed processing-time expectations.

KPI 06 — Backlog

Category: Operational Monitoring

Definition:
The number of unique service requests that have not yet reached a final outcome at the reporting date.

Calculation Formula:

Backlog = COUNT(DISTINCT Request_ID WHERE Current_Status NOT IN ('Completed', 'Rejected', 'Cancelled'))

Measurement Rules:

- Include requests with non-final statuses such as Submitted, Under Review, Pending Documents, and Approved.
- Exclude Completed, Rejected, and Cancelled requests.
- Use the latest recorded status for each request.
- Treat the reporting date as a snapshot date rather than a submission-date measure.

Business Value:
Identifies outstanding workload and helps management monitor unresolved service requests.

KPI 07 — Rejection Rate

Category: Service Outcomes

Definition:
The percentage of closed service requests that ended with a Rejected outcome.

Calculation Formula:

Rejection Rate (%) =

(Rejected Requests / Total Closed Requests) × 100

Where:

Total Closed Requests = Completed + Rejected + Cancelled

Measurement Rules:

- Count each unique request once.
- Include only final closed outcomes.
- Exclude open and in-progress requests.
- Use the final outcome recorded for each request.

Business Value:
Helps identify services with high rejection levels and potential issues in application requirements or service processes.

KPI 08 — Appointment Attendance Rate

Category: Appointment Performance

Definition:
The percentage of appointments with a final attendance outcome that resulted in attendance.

Calculation Formula:

Appointment Attendance Rate (%) =

(Attended Appointments / Appointments with Final Attendance Outcomes) × 100

Where:

Appointments with Final Attendance Outcomes = Attended + No-Show

Measurement Rules:

- Count appointments with final statuses Attended or No-Show.
- Exclude Cancelled appointments.
- Exclude Scheduled appointments that have not yet reached an attendance outcome.
- Treat rescheduling as an appointment update rather than an attendance outcome.
- Use unique appointment records.

Business Value:
Measures appointment attendance behavior and helps evaluate appointment utilization.

KPI 09 — Document Verification Success Rate

Category: Document Verification

Definition:
The percentage of document verification activities that reached a final Verified outcome.

Calculation Formula:

Document Verification Success Rate (%) =

(Verified Records / Records with Final Verification Outcomes) × 100

Where:

Records with Final Verification Outcomes = Verified + Rejected

Measurement Rules:
- Include only final Verified and Rejected outcomes.
- Exclude Requires Resubmission because it represents an intermediate outcome.
- Exclude records without a final verification outcome.
- Count unique document verification records.

Business Value:
Measures the success of document verification activities and helps identify potential document quality issues.

KPI 10 — Data Quality Score

Category: Data Governance

Definition:
The percentage of records that pass applicable data quality validation checks.

Calculation Formula:

Data Quality Score (%) =

(Total Records Passed / Total Records Checked) × 100

Measurement Rules:

- Apply validation checks to relevant datasets and fields.
- Track Records_Checked, Records_Passed, and Records_Failed for each validation check.
- Ensure Records_Checked = Records_Passed + Records_Failed.
- Aggregate counts across the selected validation checks before calculating the overall score.
- Do not calculate the score when no applicable validation results are available.
- Document validation rules and failed records for traceability.

Business Value:
Measures data reliability and supports data governance, monitoring, and continuous improvement.

4. Proposed SLA Targets

The following targets are illustrative simulation assumptions created for the project prototype.

They are not official targets published by a Saudi government entity.

Digital Service| Proposed SLA Target| SLA Measurement Basis
Building & Commercial Permits| 120 hours| From request submission to final completion
Municipal Appointment Booking| 24 hours| From booking request submission to booking confirmation
Document Verification| 24 hours| From verification request submission to final verification outcome
Municipal Service Request Tracking| 72 hours| From request submission to final request closure

SLA Interpretation Rules:

- Targets are measured in elapsed calendar hours.
- The SLA clock starts at Submission_Date.
- The SLA clock ends at Completion_Date.
- For appointment booking, Completion_Date represents booking confirmation, not the actual appointment date.
- For document verification, Completion_Date represents the final verification outcome.
- For municipal service tracking, Completion_Date represents request closure.
- For permits, Completion_Date represents the final service completion outcome.
- These values may be revised after reviewing the simulated data and prototype results.

5. Measurement and Reporting Standards

To ensure consistent KPI calculations, the following standards apply:

5.1 Reporting Period

- Use Submission_Date for request-volume analysis.
- Use Completion_Date for completed-request and processing-time analysis.
- Use the final outcome date for closed-outcome analysis where available.
- Use a reporting-date snapshot for backlog analysis.
- Use the relevant appointment or verification outcome records for their respective KPIs.

5.2 Data Integrity

- Use unique identifiers to avoid duplicate counting.
- Validate timestamp formats and chronological order.
- Exclude invalid or incomplete records from calculations where required.
- Document missing values and data quality exceptions.
- Ensure the latest request status is consistent with its status history.

5.3 Aggregation Dimensions

The initial reporting framework supports analysis by:

- Digital Service.
- Reporting Period.
- Request Type, where applicable.
- Current Status.
- Final Outcome.

Additional dimensions may be introduced when supported by the approved data structure.

6. Data Dependencies

The KPI framework depends on the following datasets defined in the Data Dictionary:

Dataset| Related KPIs
Service_Catalog| SLA Compliance Rate, Median Processing Time
Service_Requests| Service Volume, Completed Requests, Completion Rate, Median Processing Time, SLA Compliance Rate, Backlog, Rejection Rate
Request_Status_History| Status validation and status transition analysis
Appointments| Appointment Attendance Rate
Document_Verification| Document Verification Success Rate
Public_Benchmark_Data| External benchmarking and contextual analysis Data quality validation will initially be performed through documented validation rules and processing outputs. 
A dedicated Data_Quality_Results dataset may be introduced in a later implementation phase if required.

7. Assumptions and Limitations

- The platform represents a simulated municipal government environment.
- All proposed KPIs are analytical definitions for the project prototype.
- SLA targets are illustrative and must not be interpreted as official service commitments.
- The initial SLA calculations use calendar hours rather than business hours.
- The initial framework focuses on request-level operational performance.
- Public benchmark data must remain distinguishable from synthetic transactional data.
- KPI results must not be presented as real government performance statistics.
- Final calculations will be validated against the generated datasets and implemented analytical model.

8. Future Enhancements

Potential future enhancements include:

- Overdue Open Requests.
- SLA Breach Rate for Open Requests.
- Average Processing Time by Service.
- Monthly Service Demand Trends.
- Service Performance Comparison.
- Data Quality Trends.
- Request Status Transition Analysis.
- Service-Level Benchmarking.

These enhancements will be considered after the initial data model and KPI calculations have been implemented and validated.

---

Document Owner: GovTech Intelligence & Data Governance Platform — Project Documentation
Status: Initial Proposed Framework
