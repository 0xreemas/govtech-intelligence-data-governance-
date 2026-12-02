
Data Source Strategy

Project: GovTech Intelligence & Data Governance Platform
Domain: Saudi Municipal Digital Services
Document Status: Initial Draft — Pending Source Validation
Last Updated: 2 December 2026

1. Purpose

This document defines the data sourcing approach for the GovTech municipal services platform.

The project simulates a municipal digital services environment in Saudi Arabia. It combines publicly available government data, where accessible and appropriately licensed, with clearly identified synthetic operational data.

The purpose is to create a realistic and reproducible analytical environment without using confidential, restricted, or personally identifiable information.

2. Project Service Scope

The platform covers four municipal digital services:

Service| Description
Building & Commercial Permits| Submission and tracking of municipal permit issuance and renewal applications
Municipal Appointment Booking| Booking, rescheduling, and cancellation of municipal appointments
Document Verification| Verification of documents attached to municipal service applications
Municipal Service Request Tracking| Submission and tracking of municipal complaints, maintenance, and inspection requests

3. Data Sourcing Principles

The project will follow these principles:

1. Public data first: Prefer official Saudi government open-data sources when relevant data is accessible.
2. License verification: Review the license and reuse conditions of each dataset before downloading, modifying, or publishing it.
3. Synthetic data transparency: Clearly label all generated operational records as synthetic.
4. No personal data: Do not collect or generate real citizens' names, national IDs, phone numbers, addresses, or actual document contents.
5. Data lineage: Record the source, retrieval date, license, transformation steps, and intended use of every external dataset.
6. Reproducibility: Keep the project structure and processing steps documented so that another person can understand and reproduce the analysis.
7. No false representation: Synthetic records must never be presented as actual transactions from a Saudi government entity.

4. Proposed Data Sources

The following sources are candidates for investigation. Their availability and suitability have not all been confirmed.

4.1 Balady Open Data and Municipal Reports

- Organization: Ministry of Municipalities and Housing.
- Potential data: Building permits, commercial permits, geographical distribution, and reporting-period statistics.
- Potential use: Provide real-world context and reference information for the Building & Commercial Permits service.
- Access status: Not yet validated. Previously attempted dashboard and API links did not load reliably.
- Data granularity: Unknown until an accessible dataset or downloadable file is confirmed.
- License status: Must be checked for the exact dataset before reuse.
- Decision: Candidate source only. Do not treat it as an available dataset until access, fields, and licensing have been verified.

4.2 National Government Entity Performance Indicators

- Platform: Saudi National Platform.
- Potential data: Government service transactions, digital take-up, completion rates, and user satisfaction indicators.
- Potential use: Benchmarking and contextual analysis of government digital service performance.
- Access status: The published performance page has been identified, but downloadable raw transaction records have not been confirmed.
- Data granularity: Aggregated performance indicators, not individual request-level records.
- License status: Verify the reuse conditions of the specific material.
- Decision: Candidate benchmarking source. It must not be used to calculate individual request processing times or operational backlog.

4.3 KAPSARC Data Portal

- Potential data: Published Saudi building permit statistics and related regional or building-type indicators.
- Potential use: Historical and geographical context for municipal permit activity.
- Access status: Dataset access and downloadable file availability require validation.
- Data granularity: Expected to be aggregated or historical; inspect the actual dataset before use.
- License status: Verify the dataset's own copyright and reuse terms.
- Decision: Candidate source for external benchmarking, not yet approved for inclusion.

4.4 Other Municipal Open-Data Portals

- Potential sources: Municipalities such as Riyadh Municipality and other Saudi municipal authorities.
- Potential data: Municipal reports, open-data catalogues, service statistics, and permit-related datasets.
- Potential use: Alternative sources if Balady data is inaccessible or insufficient.
- Access status: Not yet validated.
- License status: Must be checked individually.
- Decision: Alternative discovery path; do not assume that a published catalogue guarantees access to downloadable records.

5. Synthetic Operational Data Strategy

Since public sources may not provide individual operational transactions, the project will use synthetic data for the internal service-management model.

The following datasets will be generated:

Dataset| Purpose| Data Type
Service Catalog| Defines the four municipal services and their target service levels| Synthetic reference data
Service Requests| Stores the main application and service request records| Synthetic transactional data
Request Status History| Records every status transition throughout a request's lifecycle| Synthetic event data
Appointments| Records appointment booking and attendance information| Synthetic transactional data
Document Verification| Records document types and verification outcomes without storing document contents| Synthetic operational data

Synthetic Data Design Requirements

The generated data should:

- Represent realistic municipal service workflows.
- Include multiple regions and service categories.
- Include different request statuses and outcomes.
- Include realistic submission, review, and completion timestamps.
- Include delays, cancellations, rejections, and incomplete requests.
- Contain sufficient variation to support meaningful analysis.
- Preserve referential integrity between related datasets.
- Avoid unrealistic patterns that make the results appear artificially perfect.

Synthetic data volume will be determined after the initial schema and test records are validated.

6. Data Classification

Data Category| Classification| Usage
Official published municipal statistics| External public data, subject to license| Benchmarking and contextual analysis
Government service performance indicators| External published data, subject to reuse conditions| Performance comparison
Service Catalog| Synthetic| Service definitions and SLA configuration
Service Requests| Synthetic| Main operational analysis
Request Status History| Synthetic| Lifecycle and processing-time analysis
Appointments| Synthetic| Appointment utilization analysis
Document Verification| Synthetic| Document quality and verification analysis

7. Data Lineage and Source Register

Every external dataset must be documented using the following information:

Field| Description
Source_ID| Unique source identifier
Source_Name| Dataset or publishing organization name
Source_URL| Original source page or download location
Retrieval_Date| Date the dataset was accessed
Reporting_Period| Period covered by the data
File_Format| CSV, XLSX, JSON, PDF, or other format
License| Applicable license or reuse conditions
Original_File_Name| Name of the downloaded source file
Transformation_Steps| Documented cleaning and transformation operations
Usage_Status| Candidate, Validated, Approved, or Rejected
Limitations| Known data gaps and restrictions

8. Data Quality and Validation

Before any dataset is used, it must be assessed for:

- Completeness of required fields.
- Duplicate records.
- Data type consistency.
- Date and timestamp validity.
- Valid category values.
- Referential integrity.
- Geographic and reporting-period consistency.
- Source attribution and licensing documentation.

Synthetic data must also pass the same structural and business-rule validation checks as external data.

9. Known Limitations

1. Publicly available government datasets may contain aggregated statistics rather than individual transaction records.
2. Appointment, document verification, and request-status history data may not be publicly available.
3. Some official portals or APIs may be temporarily unavailable or may require additional access permissions.
4. Historical datasets may not represent current service operations.
5. Benchmarking across different government entities requires careful interpretation because service definitions and measurement methods may differ.

10. Current Source Validation Status

Source| Access Confirmed| Dataset Download Confirmed| License Verified| Current Decision
Balady Open Data| No| No| No| Candidate
National Government Performance Indicators| Partial — published page identified| No| No| Candidate
KAPSARC| Not yet validated| Not yet validated| No| Candidate
Other Municipal Portals| Not yet validated| Not yet validated| No| Candidate
Synthetic Operational Data|Planned — Not generated yet| Applicable| Not applicable to external reuse| Planned

Important: A candidate source is not an approved project dataset. Approval requires confirmation of access, actual fields, reporting period, and reuse conditions.

11. Next Steps

1. Finalize the logical data model and data dictionary.
2. Create a small synthetic prototype for the four municipal services.
3. Validate the relationships and business rules.
4. Continue investigating accessible official datasets for benchmarking.
5. Record each validated external dataset in the source register.
6. Begin the SQL database design only after the initial schema is reviewed.

---

Project Note: This is an independent portfolio project using a simulated Saudi municipal services environment. It is not an official system or commissioned project of Balady, the Ministry of Municipalities and Housing, SDAIA, or any other government entity.

