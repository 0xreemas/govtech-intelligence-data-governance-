
Data Dictionary

Project: GovTech Intelligence & Data Governance Platform
Domain: Saudi Municipal Digital Services
Document Status: Initial Draft — Proposed Logical Schema
Last Updated: 2 December 2026

1. Purpose

This document defines the proposed data structure for the platform.

It describes the datasets, fields, data types, definitions, and validation rules required to support municipal service performance analysis and data governance.

The initial schema is designed for PostgreSQL and can be adapted during implementation.

All operational records described in this document are synthetic unless explicitly identified as external public data.

2. Data Model Overview

The proposed model contains six datasets:

Dataset| Description| Record Type
Service_Catalog| Defines municipal services and their operational targets| Reference
Service_Requests| Stores the main municipal service requests| Transactional
Request_Status_History| Tracks request status transitions| Event History
Appointments| Stores appointment booking and attendance records| Transactional
Document_Verification| Stores document verification outcomes| Operational
Public_Benchmark_Data| Stores approved external government statistics| External Reference

Relationship Overview

- One service can have many service requests.
- One service request can have many status history events.
- One service request can have multiple appointments.
- One service request can have multiple document verification records.
- Public benchmark data is maintained separately from synthetic operational transactions.


3. Dataset Definitions

3.1 Service_Catalog

Purpose: Defines the four municipal digital services and their service-level targets.

Data classification: Synthetic reference data.

Field| Data Type| Description| Example
Service_ID| VARCHAR(20)| Unique identifier for each service| SRV001
Service_Name| VARCHAR(100)| Official project service name| Building & Commercial Permits
Service_Category| VARCHAR(50)| Service classification| Permits
Service_Description| TEXT| Description of the service| Permit issuance and renewal
Target_SLA_Hours| INTEGER| Target service completion time in hours| 72
Responsible_Department| VARCHAR(100)| Simulated department responsible for the service| Permits Department
Is_Active| BOOLEAN| Indicates whether the service is active| TRUE

Proposed service categories:

Service_ID| Service_Name| Service_Category
SRV001| Building & Commercial Permits| Permits
SRV002| Municipal Appointment Booking| Appointments
SRV003| Document Verification| Verification
SRV004| Municipal Service Request Tracking| Service Requests

Business Rules:

- Service_ID must be unique.
- Service_Name must not be null.
- Target_SLA_Hours must be greater than zero.
- Service categories must use approved values.

Note: SLA targets are illustrative project assumptions and must not be presented as actual government service commitments.

3.2 Service_Requests

Purpose: Main transactional dataset containing all simulated municipal service applications and requests.

Data classification: Synthetic operational data.

Field| Data Type| Description| Example
Request_ID| VARCHAR(30)| Unique request identifier| REQ000001
Service_ID| VARCHAR(20)| Reference to Service_Catalog| SRV001
Submission_Date| TIMESTAMPZ| Date and time the request was submitted| 2026-11-01 09:30:00
Current_Status| VARCHAR(30)| Latest request status| Under Review
Priority| VARCHAR(20)| Request priority| Normal
Region| VARCHAR(50)| Simulated Saudi administrative region| Eastern Province
City| VARCHAR(50)| Simulated city| Dammam
Completion_Date| TIMESTAMPZ| Date and time the request was completed| 2026-11-03 14:00:00
Closure_Date| TIMESTAMPTZ|Date and Time when the request was closed
Rejection_Reason| VARCHAR(150)| Reason for rejection, if applicable| Missing information
Last_Updated_At| TIMESTAMPZ| Latest update timestamp| 2026-11-03 14:00:00

Proposed Current_Status values:

- Submitted
- Under Review
- Pending Documents
- Approved
- Rejected
- Completed
- Cancelled

Business Rules:
- Request_ID must be unique.
- Service_ID must exist in Service_Catalog.
- Submission_Date must not be null.
- Completion_Date must be null for requests that have not reached a completed state.
- Completion_Date must not be earlier than Submission_Date.
- Rejection_Reason should be populated for rejected requests.
- Current_Status must use an approved status value.

Important: Current_Status represents the latest status only. The full sequence of status changes is stored in Request_Status_History.

3.3 Request_Status_History

Purpose: Records the sequence of status changes for each request.

This dataset is important for analyzing processing stages, identifying bottlenecks, and understanding where delays occur.

Data classification: Synthetic event data.

Field| Data Type| Description| Example
Event_ID| BIGINT| Unique status event identifier| 100001
Request_ID| VARCHAR(30)| Related request identifier| REQ000001
Previous_Status| VARCHAR(30)| Status before the change; null for the initial event| Submitted
New_Status| VARCHAR(30)| Status after the change| Under Review
Event_Timestamp| TIMESTAMP| Date and time the status changed| 2026-11-01 10:15:00
Change_Reason| VARCHAR(150)| Reason or explanation for the status transition| Initial review

Business Rules:

- Event_ID must be unique.
- Request_ID must exist in Service_Requests.
- Event_Timestamp must not be earlier than the request Submission_Date.
- The first event should have no Previous_Status.
- Subsequent events should follow valid status transitions.
- Events for each request must be chronologically ordered.

Analytical Use Cases:

- Time spent in each processing stage.
- Average review duration.
- Frequency of requests returned for missing documents.
- Identification of workflow bottlenecks.

3.4 Appointments

Purpose: Stores municipal appointment bookings associated with service requests.

Data classification: Synthetic operational data.

Field| Data Type| Description| Example
Appointment_ID| VARCHAR(30)| Unique appointment identifier| APT000001
Request_ID| VARCHAR(30)| Related service request identifier| REQ000001
Booking_Date| TIMESTAMP| Date and time the appointment was booked| 2026-11-01 11:00:00
Appointment_Date| TIMESTAMP| Scheduled appointment date and time| 2026-11-05 09:00:00
Attendance_Status| VARCHAR(20)| Attendance outcome| Attended
Cancellation_Reason| VARCHAR(150)| Reason for cancellation, if applicable| Applicant unavailable
Last_Updated_At| TIMESTAMP| Latest appointment update timestamp| 2026-11-02 12:00:00

Proposed Attendance_Status values:

- Scheduled
- Attended
- No-Show
- Cancelled
- Rescheduled

Business Rules:

- Appointment_ID must be unique.
- Request_ID must exist in Service_Requests.
- Appointment_Date must be later than or equal to Booking_Date when initially booked.
- Cancellation_Reason should be populated for cancelled appointments.
- A rescheduled appointment should be represented consistently and should not be counted as an additional completed attendance.

3.5 Document_Verification

Purpose: Stores the verification results of documents submitted as part of municipal service requests.

The project will store document metadata and verification outcomes only. It will not store actual document contents, identity documents, or personal information.

Data classification: Synthetic operational data.

Field| Data Type| Description| Example
Verification_ID| VARCHAR(30)| Unique verification record identifier| VER000001
Request_ID| VARCHAR(30)| Related service request identifier| REQ000001
Document_Type| VARCHAR(50)| Type of document being verified| Building Plan
Verification_Status| VARCHAR(20)| Verification outcome| Verified
Verification_Date| TIMESTAMP| Date and time of verification| 2026-11-02 13:30:00
Failure_Reason| VARCHAR(150)| Reason for unsuccessful verification, if applicable| Incomplete document
Verification_Method| VARCHAR(30)| Simulated verification method| Manual Review

Proposed Verification_Status values:

- Pending
- Verified
- Rejected
- Requires Resubmission

Business Rules:
- Verification_ID must be unique.
- Request_ID must exist in Service_Requests.
- Verification_Date must not precede the related request Submission_Date.
- Failure_Reason should be populated for rejected or resubmission cases.
- Document_Type must use an approved category.
- No actual document content or personal identifier may be stored.

3.6 Public_Benchmark_Data

Purpose: Stores approved external government statistics for contextual analysis and benchmarking.

This dataset must remain separate from synthetic transactional data.

Data classification: External public data, subject to source-specific licensing and reuse conditions.

Field| Data Type| Description| Example
Benchmark_ID| BIGINT| Unique benchmark record identifier| 500001
Source_ID| VARCHAR(30)| Identifier of the registered source| SRC001
Source_Name| VARCHAR(150)| Publishing organization or platform| Official Municipal Data Source
Reporting_Period| VARCHAR(20)| Reporting period| 2025
Region| VARCHAR(50)| Geographic area, if provided| Eastern Province
License_Type| VARCHAR(100)| Type of license or reuse conditions| Pending verification
Metric_Name| VARCHAR(100)| Published metric name| Building Permits Count
Metric_Value| NUMERIC(18,2)| Published numeric value| 12500
Unit| VARCHAR(30)| Measurement unit| Permits
Retrieval_Date| DATE| Date the data was retrieved| 2026-12-02
Source_URL| TEXT| Original dataset or publishing page| Official source URL

Business Rules:

- Benchmark_ID must be unique.
- Source_ID must reference a documented source.
- Metric_Value must use a valid numeric value.
- Reporting_Period must reflect the original dataset.
- Source_URL and license information must be documented before publication.
- No benchmark record may be presented as an individual service transaction.

Note: The example values are illustrative placeholders, not actual published statistics.

4. Key Relationships and Keys

Parent Dataset| Parent Key| Child Dataset| Foreign Key
Service_Catalog| Service_ID| Service_Requests| Service_ID
Service_Requests| Request_ID| Request_Status_History| Request_ID
Service_Requests| Request_ID| Appointments| Request_ID
Service_Requests| Request_ID| Document_Verification| Request_ID

Public_Benchmark_Data is maintained separately and does not have a direct transactional relationship with Service_Requests.

5. Data Types and Conventions

The following conventions will be used:

- VARCHAR: Text identifiers and short categorical values.
- TEXT: Longer descriptions and notes.
- INTEGER / BIGINT: Whole numbers and numeric identifiers.
- NUMERIC: Published numerical measurements requiring precision.
- BOOLEAN: True/false values.
- DATE: Calendar dates without a time component.
- TIMESTAMP: Date and time values.

All timestamps will be stored consistently using the Saudi Arabia time zone convention ("Asia/Riyadh") when generating and interpreting synthetic operational records.

Identifiers will be generated as synthetic project identifiers and will not represent actual government transaction IDs.

6. Initial Data Quality Rules

The following checks will be implemented during data preparation and validation.

Rule ID| Dataset| Validation Rule
DQ001| Service_Requests| Request_ID must be unique
DQ002| Service_Requests| Service_ID must exist in Service_Catalog
DQ003| Service_Requests| Submission_Date must not be null
DQ004| Service_Requests| Completion_Date cannot precede Submission_Date
DQ005| Request_Status_History| Every Request_ID must exist in Service_Requests
DQ006| Request_Status_History| Event timestamps must be chronologically valid
DQ007| Appointments| Every Request_ID must exist in Service_Requests
DQ008| Appointments| Appointment_Date must be valid relative to Booking_Date
DQ009| Document_Verification| Every Request_ID must exist in Service_Requests
DQ010| Document_Verification| Verification_Date must not precede Submission_Date
DQ011| Public_Benchmark_Data| Source attribution must be documented
DQ012| Public_Benchmark_Data| License and reuse conditions must be reviewed

7. Planned Analytical Measures
The schema is intended to support the following measures:

Measure| Required Fields
Total Requests| Request_ID
Completed Requests| Current_Status
Completion Rate| Completed Requests / Eligible Requests
Average Processing Time| Submission_Date, Completion_Date
SLA Compliance Rate| Processing Time, Target_SLA_Hours
Backlog| Current_Status
Rejection Rate| Current_Status, Rejection_Reason
Appointment Attendance Rate| Attendance_Status
Document Verification Success Rate| Verification_Status
Time in Processing Stage| Event_Timestamp, New_Status

Metric definitions, exclusions, and calculation rules will be finalized in the KPI Dictionary after the schema and synthetic data are validated.

8. Design Limitations and Future Extensions

The initial model is designed for portfolio project scope and may be extended later.

Potential future additions include:

- Department-level performance.
- Inspection scheduling and outcomes.
- Geographic service coverage.
- Service feedback and satisfaction.
- Data quality issue logs.
- Data source and transformation lineage.
- User-role and access-control simulation.

These extensions will be considered only when they add analytical or governance value.

---

Document Control: This is a proposed logical schema. Field definitions and relationships may be revised after the initial synthetic data prototype and validation tests.
