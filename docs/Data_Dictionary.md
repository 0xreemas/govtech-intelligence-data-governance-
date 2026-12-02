

Data Dictionary

Project: GovTech Intelligence & Data Governance Platform
Domain: Saudi Municipal Digital Services
Database: PostgreSQL
Document Status: Revised Logical Schema — Proposed
Last Updated: 2 December 2026

---

1. Purpose

This document defines the proposed logical data structure for the GovTech Intelligence & Data Governance Platform.

It describes the datasets, fields, data types, relationships, business definitions, and validation rules required to support municipal digital service performance analysis and data governance.

The initial schema is designed for PostgreSQL and may be refined during implementation and data validation.

All operational records are synthetic unless explicitly identified as external public data.

The platform is an independent portfolio simulation and does not represent an actual government operational system.

2. Data Model Overview

The proposed initial data model contains six datasets:

Dataset| Description| Record Type
Service_Catalog| Defines municipal digital services and their operational targets| Reference
Service_Requests| Stores the main municipal service requests| Transactional
Request_Status_History| Tracks request status transitions over time| Event History
Appointments| Stores appointment booking and attendance records| Transactional
Document_Verification| Stores document verification outcomes| Operational
Public_Benchmark_Data| Stores approved external government statistics| External Reference

2.1 Relationship Overview

The proposed relationships are:

- One service in Service_Catalog can have many service requests.
- One service request can have many status history events.
- One service request can have multiple appointment records.
- One service request can have multiple document verification records.
- Public benchmark data is maintained separately from synthetic operational transactions.

2.2 Service Representation

Each of the four approved municipal digital services is represented in Service_Catalog.

Each submitted service transaction is represented by one main record in Service_Requests.

Appointments and document verification records represent activities associated with their corresponding service requests. They are not automatically treated as separate service requests.

The service representation is as follows:

Service| Main Request Representation| Related Dataset
Building & Commercial Permits| Permit application request| Document_Verification
Municipal Appointment Booking| Appointment booking request| Appointments
Document Verification| Document verification service request| Document_Verification
Municipal Service Request Tracking| Municipal report, maintenance, or inspection request| Appointments and Document_Verification where applicable

---

3. Dataset Definitions

3.1 Service_Catalog

Purpose: Defines the four approved municipal digital services and their illustrative service-level targets.

Data Classification: Synthetic reference data.

Field| Data Type| Description| Example
Service_ID| VARCHAR(20)| Unique identifier for each service| SRV001
Service_Name| VARCHAR(100)| Approved project service name| Building & Commercial Permits
Service_Category| VARCHAR(50)| Service classification| Permits
Service_Description| TEXT| Description of the service| Permit issuance and renewal
Target_SLA_Hours| INTEGER| Illustrative target completion time in hours| 72
Responsible_Department| VARCHAR(100)| Simulated department responsible for the service| Permits Department
Is_Active| BOOLEAN| Indicates whether the service is active| TRUE

Approved Service Records:

Service_ID| Service_Name| Service_Category
SRV001| Building & Commercial Permits| Permits
SRV002| Municipal Appointment Booking| Appointments
SRV003| Document Verification| Verification
SRV004| Municipal Service Request Tracking| Service Requests

Business Rules:
- Service_ID must be unique and not null.
- Service_Name must not be null.
- Target_SLA_Hours must be greater than zero.
- Service categories must use approved values.
- Each service must have a defined responsible department.
- Service names must remain consistent across project datasets and documentation.

Note: SLA targets are illustrative project assumptions. They must not be presented as actual government service commitments.

3.2 Service_Requests

Purpose: Stores the main transactional records for all simulated municipal digital service requests.

Data Classification: Synthetic operational data.

Field| Data Type| Description| Example
Request_ID| VARCHAR(30)| Unique request identifier| REQ000001
Service_ID| VARCHAR(20)| Reference to Service_Catalog| SRV001
Request_Type| VARCHAR(50)| Subtype of request where applicable| Building Permit
Submission_Date| TIMESTAMPTZ| Date and time the request was submitted| 2026-11-01 09:30:00+03
Current_Status| VARCHAR(30)| Latest request status| Under Review
Priority| VARCHAR(20)| Request priority| Normal
Region| VARCHAR(50)| Simulated Saudi administrative region| Eastern Province
City| VARCHAR(50)| Simulated city| Dammam
Completion_Date| TIMESTAMPTZ| Date and time the request was successfully completed| 2026-11-03 14:00:00+03
Closure_Date| TIMESTAMPTZ| Date and time the request reached a final closed state| 2026-11-03 14:00:00+03
Rejection_Reason| VARCHAR(150)| Reason for rejection, if applicable| Missing information
Last_Updated_At| TIMESTAMPTZ| Latest record update timestamp| 2026-11-03 14:00:00+03

Proposed Current_Status Values:

- Submitted
- Under Review
- Pending Documents
- Approved
- Rejected
- Completed
- Cancelled

Request_Type Examples:

Request_Type may be used to distinguish different types of requests, particularly within Municipal Service Request Tracking.

Examples include:

- Building Permit
- Commercial Permit
- Appointment Booking
- Document Verification
- Maintenance Request
- Inspection Request
- Municipal Report

Request_Type may be null when the service does not require a more specific subtype.

For SRV004, Request_Type must be populated to distinguish maintenance, inspection, and municipal report requests.

Status Definitions:

Status| Definition| Final Status?
Submitted| Request has been received| No
Under Review| Request is being reviewed| No
Pending Documents| Additional documents or information are required| No
Approved| Request has received approval but may still require further processing| No
Rejected| Request has been rejected| Yes
Completed| Request processing has been successfully completed| Yes
Cancelled| Request has been cancelled| Yes

Business Rules:

- Request_ID must be unique and not null.
- Service_ID must exist in Service_Catalog.
- Submission_Date must not be null.
- Current_Status must use an approved status value.
- Completion_Date must be populated only when Current_Status is Completed.
- Completion_Date must not be earlier than Submission_Date.
- Closure_Date must be populated for final statuses: Completed, Rejected, and Cancelled.
- Closure_Date must not be earlier than Submission_Date.
- Completion_Date and Closure_Date should represent the same timestamp for successfully completed requests.
- Rejection_Reason should be populated for rejected requests.
- Request_Type must be populated for Municipal Service Request Tracking records.
- Current_Status represents the latest status only. The full status transition sequence is stored in Request_Status_History.

Important Business Definitions:

- Completion_Date represents successful completion of a request.
- Closure_Date represents the end of the request lifecycle, regardless of whether it was completed, rejected, or cancelled.
- Approved is not automatically considered a completed request.
- Rejected and cancelled requests must not be counted as completed requests.

3.3 Request_Status_History

Purpose: Records the chronological sequence of status changes for each service request.
This dataset supports processing-stage analysis, workflow monitoring, and identification of operational bottlenecks.

Data Classification: Synthetic event data.

Field| Data Type| Description| Example
Event_ID| BIGINT| Unique status event identifier| 100001
Request_ID| VARCHAR(30)| Related service request identifier| REQ000001
Previous_Status| VARCHAR(30)| Status before the transition; null for the initial event| NULL
New_Status| VARCHAR(30)| Status after the transition| Submitted
Event_Timestamp| TIMESTAMPTZ| Date and time the status event occurred| 2026-11-01 09:30:00+03
Change_Reason| VARCHAR(150)| Reason or explanation for the status transition| Initial submission

Example Status History:

Event_ID| Request_ID| Previous_Status| New_Status
100001| REQ000001| NULL| Submitted
100002| REQ000001| Submitted| Under Review
100003| REQ000001| Under Review| Pending Documents
100004| REQ000001| Pending Documents| Under Review
100005| REQ000001| Under Review| Completed

Business Rules:

- Event_ID must be unique and not null.
- Request_ID must exist in Service_Requests.
- Event_Timestamp must not be earlier than the related request Submission_Date.
- The first event for each request must have Previous_Status set to NULL.
- The first event must have New_Status set to Submitted.
- Subsequent events must have Previous_Status matching the preceding event's New_Status.
- Subsequent events must follow valid status transitions.
- Events for each request must be chronologically ordered.
- The latest New_Status must match the Current_Status in Service_Requests.
- Each request must have at least one initial status event.

Analytical Use Cases:

- Time spent in each processing stage.
- Average duration of review stages.
- Frequency of requests returned for missing documents.
- Identification of workflow bottlenecks.
- Analysis of repeated status transitions.

3.4 Appointments

Purpose: Stores municipal appointment bookings associated with service requests.

A service request may have one or more appointment records depending on its operational workflow.

Data Classification: Synthetic operational data.

Field| Data Type| Description| Example
Appointment_ID| VARCHAR(30)| Unique appointment identifier| APT000001
Request_ID| VARCHAR(30)| Related service request identifier| REQ000001
Booking_Date| TIMESTAMPTZ| Date and time the appointment was booked| 2026-11-01 11:00:00+03
Appointment_Date| TIMESTAMPTZ| Scheduled appointment date and time| 2026-11-05 09:00:00+03
Attendance_Status| VARCHAR(20)| Appointment attendance outcome or current state| Attended
Cancellation_Reason| VARCHAR(150)| Reason for cancellation, if applicable| Applicant unavailable
Last_Updated_At| TIMESTAMPTZ| Latest appointment record update timestamp| 2026-11-02 12:00:00+03

Proposed Attendance_Status Values:

- Scheduled
- Attended
- No-Show
- Cancelled

Business Rules:

- Appointment_ID must be unique and not null.
- Request_ID must exist in Service_Requests.
- Appointment_Date must be later than or equal to Booking_Date when initially booked.
- Cancellation_Reason should be populated for cancelled appointments.
- Attendance_Status must use an approved value.
- Rescheduling is treated as an update to the appointment date and is not counted as a separate attendance outcome.
- Last_Updated_At must not be earlier than Booking_Date.
- Appointment records must be associated with an appropriate service request.

Important: Appointment booking and attendance are separate operational activities. A scheduled or cancelled appointment must not automatically be counted as a completed municipal service request.

3.5 Document_Verification

Purpose: Stores document verification results associated with municipal service requests.

The dataset contains document metadata and verification outcomes only. It does not store actual document contents, identity documents, or personal information.

Data Classification: Synthetic operational data.

Field| Data Type| Description| Example
Verification_ID| VARCHAR(30)| Unique verification record identifier| VER000001
Request_ID| VARCHAR(30)| Related service request identifier| REQ000001
Document_Type| VARCHAR(50)| Type of document being verified| Building Plan
Verification_Status| VARCHAR(30)| Verification outcome| Verified
Verification_Date| TIMESTAMPTZ| Date and time of verification| 2026-11-02 13:30:00+03
Failure_Reason| VARCHAR(150)| Reason for unsuccessful verification, if applicable| Incomplete document
Verification_Method| VARCHAR(30)| Simulated verification method| Manual Review

Proposed Verification_Status Values:

- Pending
- Verified
- Rejected
- Requires Resubmission

Business Rules:

- Verification_ID must be unique and not null.
- Request_ID must exist in Service_Requests.
- Verification_Date must not precede the related request Submission_Date.
- Failure_Reason should be populated for rejected or resubmission cases.
- Verification_Status must use an approved value.
- Document_Type must use an approved category.
- Verification_Method must use documented values.
- No actual document content, personal identifier, or confidential information may be stored.
- Multiple verification records may exist for the same request when documents are reviewed or resubmitted.

3.6 Public_Benchmark_Data

Purpose: Stores approved external government statistics for contextual analysis and benchmarking.

This dataset must remain separate from synthetic operational transaction data.

Data Classification: External public data, subject to source-specific licensing and reuse conditions.

Field| Data Type| Description| Example
Benchmark_ID| BIGINT| Unique benchmark record identifier| 500001
Source_ID| VARCHAR(30)| Identifier of the registered data source| SRC001
Source_Name| VARCHAR(150)| Publishing organization or platform| Official Municipal Data Source
Reporting_Period| VARCHAR(20)| Original reporting period| 2025
Region| VARCHAR(50)| Geographic area, if provided| Eastern Province
License_Type| VARCHAR(100)| License or reuse conditions| Pending verification
Metric_Name| VARCHAR(100)| Published metric name| Building Permits Count
Metric_Value| NUMERIC(18,2)| Published numeric value| 12500
Unit| VARCHAR(30)| Measurement unit| Permits
Retrieval_Date| DATE| Date the data was retrieved| 2026-12-02
Source_URL| TEXT| Original dataset or publishing page| Official source URL

Business Rules:

- Benchmark_ID must be unique and not null.
- Source_ID must reference a documented source in the project source register.
- Metric_Value must contain a valid numeric value.
- Reporting_Period must reflect the original dataset.
- Source_URL and license information must be documented before publication.
- Data must retain its original source attribution.
- No benchmark record may be presented as an individual service transaction.
- External benchmark data must remain distinguishable from synthetic operational data.

Note: Example values are illustrative placeholders and do not represent actual published statistics.

---

4. Key Relationships and Keys

Parent Dataset| Parent Key| Child Dataset| Foreign Key
Service_Catalog| Service_ID| Service_Requests| Service_ID
Service_Requests| Request_ID| Request_Status_History| Request_ID
Service_Requests| Request_ID| Appointments| Request_ID
Service_Requests| Request_ID| Document_Verification| Request_ID

Relationship Notes:

- Service_Catalog to Service_Requests: One-to-Many.
- Service_Requests to Request_Status_History: One-to-Many.
- Service_Requests to Appointments: One-to-Many.
- Service_Requests to Document_Verification: One-to-Many.
- Public_Benchmark_Data is maintained separately and does not have a direct transactional relationship with Service_Requests.

The Source_ID in Public_Benchmark_Data refers to a source documented in the project's source register. The source register is maintained as documentation and is not currently part of the six-dataset transactional model.

---

5. Data Types and Conventions

The following PostgreSQL conventions will be used:
Data Type| Usage
VARCHAR| Text identifiers and short categorical values
TEXT| Longer descriptions and notes
INTEGER| Whole numbers
BIGINT| Large numeric identifiers
NUMERIC| Numeric measurements requiring precision
BOOLEAN| True/false values
DATE| Calendar dates without a time component
TIMESTAMPTZ| Date and time values with time zone awareness

Timestamp Standard:

- All operational timestamp fields will use TIMESTAMPTZ.
- Timestamps will be generated and interpreted using the Asia/Riyadh time zone.
- PostgreSQL stores TIMESTAMPTZ values internally in a normalized form and displays them according to the configured session time zone.
- The project will use a consistent time zone convention when generating, querying, and reporting timestamps.

Identifier Standard:

Identifiers will be generated as synthetic project identifiers and will not represent actual government transaction IDs.

Nullability Standard:

Fields that are not applicable to a particular request or operational event may be null, subject to the documented business rules.

---

6. Initial Data Quality Rules

The following validation checks will be implemented during data preparation and validation.

Rule ID| Dataset| Validation Rule
DQ001| Service_Requests| Request_ID must be unique and not null
DQ002| Service_Requests| Service_ID must exist in Service_Catalog
DQ003| Service_Requests| Submission_Date must not be null
DQ004| Service_Requests| Completion_Date cannot precede Submission_Date
DQ005| Service_Requests| Closure_Date cannot precede Submission_Date
DQ006| Service_Requests| Current_Status must use an approved value
DQ007| Request_Status_History| Every Request_ID must exist in Service_Requests
DQ008| Request_Status_History| Initial Previous_Status must be null
DQ009| Request_Status_History| Event timestamps must be chronologically valid
DQ010| Request_Status_History| Latest New_Status must match Current_Status
DQ011| Appointments| Every Request_ID must exist in Service_Requests
DQ012| Appointments| Appointment_Date must be valid relative to Booking_Date
DQ013| Document_Verification| Every Request_ID must exist in Service_Requests
DQ014| Document_Verification| Verification_Date must not precede Submission_Date
DQ015| Public_Benchmark_Data| Source attribution must be documented
DQ016| Public_Benchmark_Data| License and reuse conditions must be reviewed

Data Quality Dimensions:

The initial validation process will focus on:

- Completeness: Required fields must not be missing.
- Uniqueness: Identifiers must not be duplicated.
- Validity: Values must follow defined formats and approved categories.
- Consistency: Related fields and datasets must not contradict each other.
- Referential Integrity: Foreign keys must reference existing parent records.
- Timeliness: Event timestamps must follow valid chronological rules.

Data quality results will be documented during the data preparation and validation phase.

---

7. Planned Analytical Measures

The schema is designed to support the following initial analytical measures.

Measure| Required Fields| Initial Definition
Service Volume| Request_ID, Service_ID, Submission_Date| Count of submitted service requests
Completed Requests| Request_ID, Current_Status, Completion_Date| Count of successfully completed requests
Completion Rate| Current_Status, Request_ID| Completed requests divided by eligible closed requests
Median Processing Time| Submission_Date, Completion_Date| Median elapsed time between submission and successful completion
SLA Compliance Rate| Submission_Date, Completion_Date, Target_SLA_Hours| Eligible completed requests within the SLA target divided by eligible completed requests
Backlog| Request_ID, Current_Status| Count of requests currently in open processing statuses
Rejection Rate| Request_ID, Current_Status| Rejected requests divided by eligible closed requests

Appointment Attendance Rate| Attendance_Status| Attended appointments divided by appointments with a final attendance outcome
Document Verification Success Rate| Verification_Status| Verified records divided by verification records with a final verification outcome
Time in Processing Stage| Event_Timestamp, Previous_Status, New_Status| Elapsed time between consecutive status events

7.1 Initial KPI Business Rules

Service Volume

- Counts submitted service requests.
- Each Request_ID is counted once.
- Reporting periods are based on Submission_Date.

Completed Requests

- Includes requests with Current_Status = Completed.
- Rejected and Cancelled requests are excluded.

Completion Rate

- Numerator: Requests with Current_Status = Completed.
- Denominator: Requests with a final closed status: Completed, Rejected, or Cancelled.
- Open requests are excluded from this initial completion rate calculation.

Median Processing Time

- Calculated using successfully completed requests only.
- Processing time is measured from Submission_Date to Completion_Date.
- The initial implementation uses elapsed hours rather than business hours.
- Requests without a valid Completion_Date are excluded.

SLA Compliance Rate

- Calculated using successfully completed and eligible requests only.
- A request is compliant when its elapsed processing time does not exceed its applicable Target_SLA_Hours.
- Open overdue requests will be monitored separately.
- SLA targets are illustrative project assumptions.

Backlog

The following statuses are considered open:

- Submitted
- Under Review
- Pending Documents

Approved requests will not automatically be included in the backlog until their service-specific processing rules are defined.

Rejection Rate

- Numerator: Requests with Current_Status = Rejected.
- Denominator: Requests with a final closed status: Completed, Rejected, or Cancelled.
- Rejection reasons will be analyzed separately.

Data Quality Score

The initial data quality score will be calculated from validation results.

It will use the following general formula:

Data Quality Score = (Passed Validation Checks / Total Applicable Validation Checks) × 100

The calculation will require recorded validation results, including the number of records checked and the number that passed or failed each applicable rule.

The initial six-dataset model does not yet include a dedicated Data_Quality_Results table. Validation results will first be recorded through the data preparation and testing process. A dedicated results dataset may be added before implementing automated data quality reporting.

Important: Detailed KPI definitions, reporting exclusions, and final calculation rules will be documented in the separate KPI & SLA Dictionary after the initial synthetic data prototype and validation tests.

---

8. Design Limitations and Future Extensions

The initial model is designed for portfolio project scope and may be extended when additional analytical or governance requirements are identified.

Potential future additions include:

- Department-level performance.
- Inspection scheduling and outcomes.
- Geographic service coverage.
- Service feedback and satisfaction.
- Dedicated data quality results and issue logs.
- Data source and transformation lineage.
- User-role and access-control simulation.
- Appointment status history and rescheduling audit records.

These extensions will be considered only when they add meaningful analytical or data governance value.

---

9. Design Assumptions and Constraints

- The project represents a simulated municipal government environment in Saudi Arabia.
- The four approved municipal digital services define the initial project scope.
- All operational transaction records will be synthetic unless suitable public data is verified and permitted for use.


- Public benchmark data will remain separate from synthetic operational transactions.
- SLA targets are illustrative and do not represent official municipal service commitments.
- The platform is intended for analytical reporting and data governance demonstration.
- No confidential, restricted, or personally identifiable government data will be used.
- The initial implementation focuses on analytical capabilities rather than production integration with municipal systems.

---

Document Control

Document: Data Dictionary
Version: Revised Logical Schema — Proposed
Status: Subject to review and validation during synthetic data development.

Field definitions, relationships, business rules, and analytical measures may be refined after the initial data prototype and validation tests.
