
Data Architecture

Project: GovTech Intelligence & Data Governance Platform
Domain: Saudi Municipal Digital Services
Document Status: Initial Draft — Proposed Logical Data Model
Last Updated: 5 December 2026

---

1. Purpose

This document defines the proposed logical data architecture for the GovTech Intelligence & Data Governance Platform.

It describes the relationships between the project's datasets, primary keys, foreign keys, and referential integrity rules.

The architecture is designed to support reliable data integration, operational monitoring, KPI calculations, and analytical reporting.

The initial model consists of six datasets:

1. Service_Catalog
2. Service_Requests
3. Request_Status_History
4. Appointments
5. Document_Verification
6. Public_Benchmark_Data

2. Architecture Overview

The proposed architecture follows a relational data model.

Service_Catalog acts as the reference dataset for municipal digital services.

Service_Requests stores the main operational records and serves as the central transactional dataset.

Request_Status_History stores the status transitions associated with each service request.

Appointments and Document_Verification store operational activities linked to service requests.

Public_Benchmark_Data stores external reference indicators for benchmarking and comparative analysis.

3. Entity Relationship Diagram

erDiagram
    SERVICE_CATALOG ||--o{ SERVICE_REQUESTS : "has"
    SERVICE_REQUESTS ||--o{ REQUEST_STATUS_HISTORY : "tracks"
    SERVICE_REQUESTS ||--o{ APPOINTMENTS : "may have"
    SERVICE_REQUESTS ||--o{ DOCUMENT_VERIFICATION : "may require"
    SERVICE_CATALOG ||--o{ PUBLIC_BENCHMARK_DATA : "may be benchmarked by"

    SERVICE_CATALOG {
        string Service_ID PK
    }

    SERVICE_REQUESTS {
        string Request_ID PK
        string Service_ID FK
    }

    REQUEST_STATUS_HISTORY {
        string Status_History_ID PK
        string Request_ID FK
    }

    APPOINTMENTS {
        string Appointment_ID PK
        string Request_ID FK
    }

    DOCUMENT_VERIFICATION {
        string Verification_ID PK
        string Request_ID FK
    }

    PUBLIC_BENCHMARK_DATA {
        string Benchmark_ID PK
        string Service_ID FK
    }

4. Entity Definitions and Keys

4.1 Service_Catalog

Purpose: Stores the reference information for the four municipal digital services.

- Primary Key: "Service_ID"
- Referenced by: "Service_Requests.Service_ID"
- Referenced by: "Public_Benchmark_Data.Service_ID"

Each service must have a unique Service_ID.

4.2 Service_Requests

Purpose: Stores the main service request records.

- Primary Key: "Request_ID"
- Foreign Key: "Service_ID"
- References: "Service_Catalog.Service_ID"

Each request must be associated with one valid service.

A service may have multiple requests.

4.3 Request_Status_History

Purpose: Maintains the historical sequence of status changes for each service request.

- Primary Key: "Status_History_ID"
- Foreign Key: "Request_ID"
- References: "Service_Requests.Request_ID"

Each history record must belong to an existing request.

A request may have multiple status history records.

The first status event must have:

- Previous_Status = NULL
- New_Status = Submitted

Subsequent events must represent valid status transitions.

4.4 Appointments

Purpose: Stores appointment records associated with municipal service requests.

- Primary Key: "Appointment_ID"
- Foreign Key: "Request_ID"
- References: "Service_Requests.Request_ID"

Each appointment must be associated with an existing request.

A request may have multiple appointment records due to rescheduling or additional appointment activities.

Appointment records must remain distinguishable through unique Appointment_ID values.

4.5 Document_Verification

Purpose: Stores document verification activities associated with municipal service requests.

- Primary Key: "Verification_ID"
- Foreign Key: "Request_ID"
- References: "Service_Requests.Request_ID"

Each verification record must be associated with an existing request.
A request may have multiple document verification records.

Each verification activity must have a unique Verification_ID.

4.6 Public_Benchmark_Data

Purpose: Stores public benchmark indicators used for external comparisons and contextual analysis.

- Primary Key: "Benchmark_ID"
- Foreign Key: "Service_ID", where the benchmark is associated with a specific service.
- References: "Service_Catalog.Service_ID"

Benchmark records must retain their source information and reporting period.

Where a benchmark is not specific to an individual service, Service_ID may be NULL, provided the record includes an appropriate benchmark scope and source description.

5. Relationship Cardinality

Parent Dataset| Child Dataset| Relationship| Description
Service_Catalog| Service_Requests| One-to-Many| One service can have multiple requests
Service_Requests| Request_Status_History| One-to-Many| One request can have multiple status events
Service_Requests| Appointments| One-to-Many| One request can have multiple appointment records
Service_Requests| Document_Verification| One-to-Many| One request can have multiple verification records
Service_Catalog| Public_Benchmark_Data| One-to-Many| One service can have multiple benchmark records

The parent-to-child relationships are enforced through primary and foreign key constraints where applicable.

6. Primary and Foreign Key Rules

The following rules apply to the initial relational model:

1. Every primary key must be unique and non-null.
2. Every non-null foreign key must reference an existing parent record.
3. Service_ID in Service_Requests must reference Service_Catalog.
4. Request_ID in Request_Status_History must reference Service_Requests.
5. Request_ID in Appointments must reference Service_Requests.
6. Request_ID in Document_Verification must reference Service_Requests.
7. Service_ID in Public_Benchmark_Data must reference Service_Catalog when populated.
8. Duplicate records must be identified and handled during data validation.

7. Data Integrity and Consistency Rules

7.1 Request Status Consistency

- Each request must have a valid current status.
- Status history must follow a chronological sequence.
- The latest New_Status in Request_Status_History must match the Current_Status in Service_Requests.
- The first history event must represent the initial submission.

7.2 Timestamp Consistency

- Submission_Date must not be later than Completion_Date.
- Completion_Date must be populated only for Completed requests.
- Closure_Date must be populated for final outcomes where applicable.
- Operational timestamps must use a consistent TIMESTAMPTZ data type.

7.3 Appointment Consistency

- Every appointment must reference an existing request.
- Appointment status must use an approved status value.
- Rescheduling must be represented consistently without treating it as a final attendance outcome.
- Cancelled appointments must not be counted as attended or no-show appointments.

7.4 Document Verification Consistency

- Every verification record must reference an existing request.
- Verification outcomes must follow the approved status definitions.
- Requires Resubmission must not be treated as a final Verified or Rejected outcome.

7.5 Benchmark Data Consistency

- Each benchmark record must retain its original source reference.
- Reporting periods must be documented.
- Public benchmark data must remain distinguishable from synthetic transactional data.
- Benchmark records must not be presented as actual performance results generated by the simulated platform.

8. Data Model Scope and Assumptions

- The architecture represents a simulated municipal digital services environment.
- The initial model uses six datasets.
- Service_Requests is the central operational entity.
- Appointments and Document_Verification represent related activities rather than independent service requests.
- Public_Benchmark_Data is a separate reference dataset.
- The model may be refined after reviewing the generated datasets and implementing the database schema.
- No real personal or confidential government information is required.

9. Future Architecture Enhancements

Potential future enhancements include:

- A dedicated Data_Quality_Results dataset.
- A date dimension for advanced time-based reporting.
- Additional reference tables for controlled status values.
- A service-level reporting layer.
- A dimensional analytical model for Power BI.

These enhancements are outside the initial logical model and will be evaluated after the first database implementation.

---

Document Owner: GovTech Intelligence & Data Governance Platform — Project Documentation
Status: Initial Proposed Logical Data Model
