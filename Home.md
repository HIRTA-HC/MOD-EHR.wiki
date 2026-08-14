# MOD-EHR

<a name="readme-top"></a>



<!-- PROJECT LOGO -->
<br />
<div align="center">

  <h3 align="center">MOD-EHR</h3>

  <p align="center">
    Documentation for Health Connector's MOD-EHR middleware product.
  </p>
</div>


<!-- ABOUT THE PROJECT -->
## Product Overview


### Focus of the Product

The Heart of Iowa Regional Transit Agency (HIRTA) was awarded a Phase 2 and Phase 3 agreement of the ITS4US Program for its proposed concept “Health Connector: Bridging the Gap Between Healthcare and Transportation” (Health Connector) by the United States Department of Transportation (USDOT). The goal of this project is to implement a scalable and replicable solution that enables inclusive access to non-emergency medical transportation for all populations and their caregivers by resolving transportation access barriers with the use of advanced technologies

Health Connector is an innovative solution that addresses various bottlenecks associated with transportation access to healthcare for HIRTA communities. Some of these challenges are key reasons behind missed appointments or the unacceptable level of preventive or as-needed healthcare in the HIRTA service area. 

The MOD-EHR Middleware is an open-source middleware product that allows data from HIRTA's transportation management system (MOD Platform TMS, also referred to as the Via Operations Center (VOC)) and the EHR Software system to be stored, aggregated and displayed in a central location. The purpose of this middleware product is to allow both the transportation provider and healthcare staff to monitor, manage, and ensure all patients have access to transportation to and from medical appointments via a webpage. Currently, the middleware uses an API provided by Via, the MOD Vendor, to gather data from the MOD Platform TMS. The MOD-EHR middleware was developed to support multiple EHR tenants, with integrations tested for both Veradigm EHR and Epic EHR.

Further documentation on the design of this system and deployment will continue to be published on the [USDOT's ITS4US Publications webpage](https://its.dot.gov/its4us/htm/publications.htm).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stakeholders

The intended audience for this middleware product includes, but is not limited to, transit operators, transit funders, healthcare providers, Medicaid, and healthcare transportation providers. While this application is specifically configured for HIRTA operations and the documentation is specific for HIRTA's deployment, it is intended to provide a general guideline for how the application could be modified for custom development or used as a basis for the development of a similar type of application for another agency or transit provider. The code and deployment instructions are specific to HIRTA's deployment with the selected vendors. Adaption of this application and/or custom development will require contractual agreements with the vendors specified above and coordination for provider-specific configurations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- GETTING STARTED -->
## Product Design

Each hospital is a tenant. A single shared deployment serves every tenant, but every record — patients, appointments, settings, logs — is tied to a `hospital_id` and strictly isolated at query time, so hospitals never see each other's data even though they share the same infrastructure. Each tenant also gets its own subdomain and branding.

Appointments reach the system three ways:
- **Epic** — polled live from a hospital's Epic FHIR API on a schedule.
- **Veradigm** — CSV files a hospital's Veradigm system drops onto an SFTP server.
- **Manual entry** — typed in directly by hospital staff (Development environments only today — see the [Admin and Tenant Users Guide](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/Admin-and-Tenant-Users-Guide.md)).

Once an appointment exists, the system tries to match it to a ride the patient already has booked with **Via** (the transportation provider), or lets staff book one on the spot. Every appointment can have two independent legs — a ride *to* it and a ride *from* it — each matched and tracked separately.

## Key Features

- **Multi-Tenant Data Isolation** — every table is partitioned by `hospital_id`, and a shared authorization layer (`auth.py`'s tenant-isolation decorator) checks every API request's Cognito token against the tenant it's trying to touch, rejecting cross-tenant access.
- **Role-Based Access** — three roles, all enforced via Cognito groups: **User Management Admin** (manages users for a hospital, or for the whole platform if their hospital is the reserved `admin` tenant), **Booking Admin** (day-to-day ride/appointment coordination), and **View Only** (read-only).
- **Appointment & Ride Coordination** — the core of the app: appointments, patient-to-Via-rider linking, and automatic ride matching against a configurable time window and location proximity, with a two-leg (to/from) structure per appointment.
- **Tenant-Specific Branding** — each hospital gets its own subdomain and a per-tenant logo/config, served from the same underlying application.
- **Automated Data Ingestion** — live polling for Epic tenants, event-driven CSV processing for Veradigm tenants, both landing in the same DynamoDB tables.
- **Centralized Administration** — a separate admin portal for onboarding hospitals, provisioning credentials, and managing users across every tenant.

## Target Users

- **Hospital Staff** (Booking Admin / View Only) — the primary end users. They work entirely inside their hospital's own subdomain, coordinating rides for their patients' appointments.
- **Platform Admins** (User Management Admin at the `admin` tenant) — onboard new hospitals, provision Epic/Veradigm/Via credentials, and manage users across every tenant from the admin portal.

## System Architecture

The application is fully serverless, built on AWS and deployed with the CDK.

- **Frontend** — a single-page app hosted on S3 and served through CloudFront, which also routes wildcard tenant subdomains and proxies `/api/*` requests to the backend.
- **Auth** — a single Amazon Cognito User Pool for every tenant. A custom `custom:hospital_id` claim on each user's token is what tenant isolation is actually built on — not separate user pools per hospital.
- **API Layer** — API Gateway, secured with a Cognito authorizer on (almost) every route, in front of one Lambda function per resource.
- **Backend Compute** — AWS Lambda for every piece of business logic: CRUD APIs, ride booking, Epic polling, Veradigm CSV processing, and the SFTP identity provider.
- **Database** — Amazon DynamoDB: five tables (Hospitals, Appointments, Patients, Settings, SFTP Logs), all partitioned by `hospital_id` (Hospitals is partitioned by its own `id`). See [EHR-Database-Architecture.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/EHR-Database-Architecture.md).
- **Integrations**:
  - **Epic** — SMART on FHIR backend service auth (per-hospital JWKS), polled on a schedule. See [EPIC-Integration-Setup-Process.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/EPIC-Integration-Setup-Process.md).
  - **Veradigm** — AWS Transfer Family SFTP server with a Lambda-backed custom identity provider, S3 + EventBridge triggering CSV processing. See [Veradigm-Integration-Multi-Tenant.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/Veradigm-Integration-Multi-Tenant.md).
  - **Via** — a single, shared (not per-tenant) account used both for on-demand ride booking and for automatically matching existing appointments to rides. See [Via-Integration-Architecture.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/Via-Integration-Architecture.md).
- **Secrets** — AWS Secrets Manager: one secret per hospital for Epic/Veradigm credentials, and a handful of shared secrets (Via, Google Maps) used across every tenant.

## Data Flow

**1. User access & API flow**
A user logs in at their hospital's subdomain → Cognito issues a JWT carrying their `custom:hospital_id` → the frontend sends that token to API Gateway → the target Lambda reads the tenant from the token and scopes every DynamoDB read/write to it.

**2. Epic polling flow**
An EventBridge rule invokes the Epic data-populator Lambda every few minutes → it finds every hospital flagged as an Epic tenant → for each, it authenticates using that hospital's Epic credentials (from Secrets Manager) and pulls appointments for patients who are linked to Via → new/updated appointments are written to DynamoDB.

**3. Veradigm ingestion flow**
A Veradigm system uploads a CSV over SFTP into its hospital's designated S3 subfolder → the upload fires an S3 event through EventBridge → the data-populator Lambda resolves which hospital the subfolder belongs to, parses and validates the CSV, and batch-writes appointment and patient records tagged with that `hospital_id`.

**4. Ride-matching flow**
On its own schedule, a Lambda re-scans open appointments and, for any patient linked to a Via rider, checks Via for a trip that lines up with the appointment's time and location — attaching it to the appointment if found, or leaving it open for staff to book manually from the Dashboard.

## Documentation Index

| Doc | What's in it |
|---|---|
| [EHR-Multi-Tenant-Deployment-Steps.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/EHR-Multi-Tenant-Deployment-Steps.md) | Deploying the stack from scratch — environment setup, Lambda layers, CDK deploy, dashboard build, custom domain. |
| [EHR-Database-Architecture.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/EHR-Database-Architecture.md) | The five DynamoDB tables, their keys/GSIs, and how queries stay tenant-isolated. |
| [API-Documentation.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/API-Documentation.md) | Every REST endpoint — auth model, request/response shapes, per-endpoint authorization rules. |
| [EPIC-Integration-Setup-Process.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/EPIC-Integration-Setup-Process.md) | Registering a hospital with Epic: credentials, SSH/JWKS setup, the incoming API list. |
| [Veradigm-Integration-Multi-Tenant.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/Veradigm-Integration-Multi-Tenant.md) | Onboarding a Veradigm provider, the required CSV format, and the SFTP-to-DynamoDB data flow. |
| [Via-Integration-Architecture.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/Via-Integration-Architecture.md) | How rides get booked on-demand vs. automatically matched to appointments. |
| [Admin-and-Tenant-Users-Guide.md](https://github.com/HIRTA-HC/MOD-EHR/blob/main/documentation/Admin-and-Tenant-Users-Guide.md) | Using the admin portal (tenants, users) and the tenant dashboard (day-to-day ride coordination). |

**New here?** Read this page first, then the deployment guide if you're standing up an environment, or the Admin and Tenant Users Guide if you're just using one.


<!-- CONTACT -->
## Reference Links

HIRTA ITS4US: [https://www.ridehirta.com/its4us](https://www.ridehirta.com/its4us)

Health Connector Site: [https://www.transithealthconnector.org](https://www.transithealthconnector.org)

USDOT ITS4US: [https://www.its.dot.gov/its4us/index.htm](https://www.its.dot.gov/its4us/index.htm)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MARKDOWN LINKS & IMAGES -->
[EHR]: images/EHR.png
[AWS-EHR]: images/AWS-EHR.PNG
[Flask-EHR]: images/Flask-EHR.PNG
[EHR-login]: images/AWS_login.PNG
[cloud-services-diagram]: images/cloud-services.png
[Add Appointment]: images/add-appointment.PNG
[Not Confirmed]: images/not-confirmed.PNG
[Ride Confirmed]: images/ride-confirmed.PNG
[python.org]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[python-url]: https://www.python.org/
[aws.amazon.com]: https://img.shields.io/badge/AWS-232F32?style=for-the-badge&logo=AmazonAWS&logoColor=white
[aws-url]: https://aws.amazon.com/
[aws.amazon.com/pm/dynamodb]: https://miro.medium.com/v2/resize:fit:655/1*bjd-Db1gbvIyxcJ8-D1AmA.png
[awsdynamo-url]: https://aws.amazon.com/pm/dynamodb/?gclid=Cj0KCQjw9vqyBhCKARIsAIIcLMFxxPZqEdK938GEeLSrt1DDbhlsak3TGhg7Ysf5AqGRH9Lnw6C5MX0aAmt5EALw_wcB&trk=390f2f77-1064-4521-bd83-27d9213b65c9&sc_channel=ps&ef_id=Cj0KCQjw9vqyBhCKARIsAIIcLMFxxPZqEdK938GEeLSrt1DDbhlsak3TGhg7Ysf5AqGRH9Lnw6C5MX0aAmt5EALw_wcB:G:s&s_kwcid=AL!4422!3!651751060005!p!!g!!dynamo%20storage!19852662209!145019198377

