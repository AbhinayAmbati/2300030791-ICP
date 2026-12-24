# PriorPath - End-to-End Prior Authorization Platform

## Internship Project Overview

**Name:** Ambati Abhinay\
**Organization:** Calibo\
**Duration:** September–October 2026

**PriorPath** is a comprehensive, full-stack healthcare **Prior Authorization (PA) Platform** developed during the internship at **Calibo** (September–October 2026). The platform digitalizes, streamlines, and automates the complete prior authorization lifecycle—connecting hospitals, physicians, authorization specialists, revenue cycle managers, insurance payers, patients, and platform administrators within one unified web application.

In traditional healthcare operations, prior authorizations rely heavily on manual faxing, fragmented spreadsheets, disconnected clinical documents, and slow back-and-forth communication between providers and insurers. PriorPath replaces those bottlenecks with structured role-based portals, real-time cross-portal synchronization, cloud data warehousing, secure clinical document management, AI-assisted readiness and clinical review, and unified operational analytics.

---

## Project Goals

- **Accelerate authorization turnaround times** by giving every stakeholder a dedicated workspace connected to the same live authorization records.
- **Reduce denials and rework** through rule-based PA determination, completeness checklists, and AI-assisted document verification before submission.
- **Maintain clinical and document transparency** by allowing doctors, authorization staff, payers, and patients to track missing documents, status updates, and payer decisions in real time.
- **Enable data-driven decision making** with interactive executive dashboards, payer scorecards, denial analysis, and source-table analytics backed by Snowflake.
- **Ensure enterprise readiness** with role-based access control, audit logging, health monitoring, automated testing, code quality analysis, and containerized deployment support.

---

## Complete Project Features

### 1. Platform Landing Page & Role-Based Access
- Public landing page presenting the platform overview, end-to-end journey, portal capabilities, and workflow highlights.
- Dedicated sign-in portals for each stakeholder role: Doctor, Authorization Staff, Revenue Manager, Payer, Patient (Customer), and Platform Administrator.
- Protected routing based on user roles so each user lands in their designated workspace.

### 2. Hospital Authorization Staff Portal
- **Workspace Dashboard:** Snapshot of active workloads, pending items, and recent notification activity.
- **Authorization Queue:** Searchable, filterable, and paginated queue displaying live authorization requests, priority levels, payer decisions, and authorization numbers.
- **Request Details:** Tabbed view consolidating patient details, clinical context, documents, checklist status, timeline, and payer status.
- **Request Preparation:** Guided multi-step workflow to select clinical orders, evaluate PA requirements, attach required documents, verify completeness, and prepare submissions.
- **Document Management & Checklist:** Upload, track, verify, and view clinical documents directly inside the portal with accurate verification states and secure signed links.
- **AI Document Check & AI Review:** Automated completeness scoring, readiness assessment, checklist matching, and pre-submission review feedback.
- **Missing Information Workflow:** Request missing clinical documentation directly from the treating physician and track fulfillment in real time.
- **Human Review & Submission:** Final manual verification, deduplicated submission tracking, direct submission to payers, and live status updates.
- **SLA Monitoring & Payer Responses:** Visibility into service-level deadlines and synchronized payer determinations (approved, denied, pending, or additional information requested).

### 3. Doctor / Clinician Portal
- **Consultation & Clinical Workflow:** Manage patient consultations, update diagnoses, prescribe medications, and create procedure/service orders.
- **Patient Records & Orders:** View patient profiles and authorization history, with newly created requests surfaced promptly.
- **Missing Document Fulfillment:** Receive targeted notifications only when Authorization Staff explicitly requests supporting documents, and upload clinical records directly back into the authorization workflow.

### 4. Revenue Manager Portal
- **Executive KPI Overview:** Track key financial and operational metrics across configurable time windows.
- **Denials & Pending Pipeline:** Analyze denial reasons, monitor pending authorizations, and review critical high-risk cases.
- **Specialty & Payer Analytics:** Compare turnaround time distributions, specialty authorization patterns, and payer scorecards.
- **Reports & Exports:** Generate and export analytical reports for operational review.
- **Operational Oversight:** Access targeted notifications for payer determinations and financial risk events alongside audit, monitoring, and storage views.

### 5. Payer / Insurance Reviewer Portal
- **Reviewer Dashboard & Urgent Queue:** Prioritize incoming and urgent prior authorization requests.
- **Eligibility & Clinical Review:** Review member eligibility, patient clinical summaries, attached documents uploaded by hospital teams, and policy criteria.
- **AI Case Brief & Clinical Analysis:** Server-side AI assistance generating structured case briefs and clinical analysis to support payer adjudication without altering business records.
- **Decision Management:** Approve, deny, place in pending status, or issue requests for additional information with decisions syncing back to hospital portals.
- **Policies & Payer Analytics:** Browse medical policies, policy retrieval views, authorization volume trends, and decision analytics.

### 6. Patient / Customer Portal
- **Authorization Tracking:** View active and historical authorizations, live status updates, and appeal tracking.
- **Health Information & Insurance:** Review consultations, health summaries, reported health issues, and insurance plan coverage details.
- **Document Center:** View required documents and upload supporting records when needed.
- **Notifications & Assistant:** Stay informed with real-time alerts and access an interactive patient assistant interface.

### 7. Platform Administration Portal
- **User & Role Management:** Create, update, enable/disable, and oversee users and role-based permissions.
- **Catalog & Rule Configuration:** Manage clinical services, insurance plans, and prior authorization rules.
- **System Health & Performance:** Monitor platform telemetry, service performance metrics, and automated health checks.
- **Audit & Storage Views:** Inspect audit trails and monitor document storage usage.

### 8. Unified Data Analytics Dashboard
- **Interactive Cross-Filtering:** Global date-range selector and specialty filters updating KPI cards and charts together.
- **Comprehensive Visual Insights:** Visual breakdown across authorization requests, payers, insurance plans, medical services, payer responses, healthcare providers, and linked clinical document signals.
- **Source Table Explorer:** Interactive charts and inspection views connected to finalized Snowflake analytical tables through secure server-side proxying.

---

## Backend Capabilities Summary

The backend is structured using a clean, modular, layered architecture separating routes, controllers, services, repositories, validation, and middleware. Key backend capabilities include:

- **Domain-Driven Modules:** Dedicated modules for Hospital Authorization Staff, Revenue Management, Doctor Clinical Workflows, Payer Adjudication, Patient/Customer Services, Platform Administration, Unified Analytics, Notifications, and AI Services.
- **Dual-Database Architecture:** Uses **Snowflake** as the primary cloud data warehouse for analytical datasets, authorization records, clinical documents, and workflow tracking, paired with **Supabase (PostgreSQL and Cloud Storage)** for user profiles, operational metadata, document storage, signed file access links, and notification persistence.
- **AI Service Layer:** Integrates **xAI Grok** securely on the server side (keeping API credentials strictly off the client) for hospital document checking, missing-information suggestions, pre-submission review, and payer clinical case briefs, supported by deterministic clinical fallback logic for high reliability.
- **Cross-Portal Notifications & Synchronization:** Centralized notification dispatcher syncing payer determinations, missing-document requests, and submission updates across hospital, doctor, revenue manager, and patient roles with caching optimizations to protect database connection pools.
- **Security & Governance:** Role-based access control, bearer token handling, request rate limiting, security headers, cross-origin configuration, CSRF protection support, input schema validation, audit logging, and telemetry middleware.
- **Quality & Deployment Readiness:** Unit and integration test suites, static code analysis, containerization, and Kubernetes deployment templates.

---

## End-to-End Platform Workflow

1. **Clinical Order Creation:** A doctor conducts a consultation, records diagnoses and medications, and initiates a procedure or service order.
2. **Authorization Determination:** Hospital Authorization Staff views the request in the Authorization Queue and checks whether prior authorization is required using configured payer and service rules.
3. **Request Preparation & AI Verification:** Staff gathers required clinical documents, verifies them against the payer checklist, and runs AI-assisted document checking and review to assess readiness.
4. **Missing Information Loop:** If required clinical evidence is missing, Staff sends a request to the doctor, who receives a targeted alert and uploads the supporting documentation back into the case.
5. **Submission to Payer:** Once complete, Staff performs final human review and submits the authorization package to the payer.
6. **Payer Adjudication:** The payer reviewer examines eligibility, policy requirements, uploaded clinical documents, and AI-generated clinical briefs before approving, denying, pending, or requesting additional information.
7. **Live Cross-Portal Sync:** Determinations and authorization numbers synchronize automatically back to the Authorization Staff queue, submission tracker, doctor updates, revenue manager alerts, and patient portal.
8. **Executive Analytics & Monitoring:** All operational and decision activity feeds into Snowflake-powered analytics dashboards, turnaround time reports, denial analyses, and platform health monitoring.

---

## Technologies & Tools Used

### Frontend
| Category | Technologies |
| --- | --- |
| Core Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling & UI System | Tailwind CSS 4, shadcn/ui, Radix UI, Lucide Icons |
| Forms & Validation | React Hook Form, Zod |
| Data Visualization | Highcharts |
| Notifications & UX | Sonner toast notifications, custom responsive shells and layouts |

### Backend
| Category | Technologies |
| --- | --- |
| Runtime & Framework | Node.js 24, Express.js, TypeScript, EJS |
| Data Warehouse | Snowflake (with connection pooling and read-only analytics querying) |
| Database & Storage | Supabase (PostgreSQL, cloud document storage, signed file URLs) |
| AI Integration | Groq API (server-side integration with deterministic fallback logic) |
| Security & Validation | Helmet, CORS, Express Rate Limit, Cookie Parser, CSRF Protection, Zod, JSON Web Tokens (JWT) |

### Testing, Quality & DevOps
| Category | Technologies |
| --- | --- |
| Automated Testing | Jest, Supertest, React Testing Library |
| Code Quality & Linting | ESLint, TypeScript strict checking, SonarQube Scanner |
| Containerization & Orchestration | Docker, Kubernetes, Helm Charts |
| CI/CD & Collaboration | Git, GitHub, GitHub Actions, Jenkins Pipelines |

---

## My Contributions

During this internship (contributing actively across both the backend and frontend repositories from **September 29, 2026 to October 11, 2026**, totaling **61 feature, architecture, integration, and fix commits** — **25 on the backend** and **36 on the frontend**, excluding merges), I was primarily responsible for designing and delivering the **foundation architecture**, **Snowflake connectivity & unified analytics**, the **complete Hospital Authorization Staff portal (frontend and backend)**, **AI-assisted review workflows**, **end-to-end document management**, **cross-portal decision synchronization**, and **production deployment stabilization**.

### 1. Project Foundation & Architecture
- Established the enterprise-grade **layered architecture** on the backend to cleanly separate routing, controllers, business services, data repositories, and middleware.
- Established the **feature-based architecture** on the frontend for scalable, maintainable multi-portal development.
- Set up the core reusable UI component foundation using **shadcn/ui**.
- Refactored backend route handling to flow consistently through dedicated controllers.
- Enhanced the public **PriorPath landing page** to showcase the complete multi-role prior authorization platform.

### 2. Snowflake Integration & Unified Data Analytics
- Integrated live **Snowflake cloud data warehouse connectivity** into the backend, including health verification and configuration support.
- Built backend analytics and **Snowflake source table visualization services** to power reporting across authorizations, payers, plans, services, responses, providers, and clinical documents.
- Developed the interactive **Unified Data Analytics Dashboard** on the frontend with KPI summaries, interactive charts, and global filtering.
- Implemented secure server-side proxy integration so finalized Snowflake analytical tables can be queried safely from the browser.

### 3. Hospital Authorization Staff Portal (Frontend)
- Built the complete suite of Authorization Staff interfaces from the ground up:
  - Workspace dashboard and dedicated sidebar navigation.
  - **Authorization Queue** with search, status filtering, and expanded pagination support.
  - Tabbed **Request Details** workspace consolidating case metadata, clinical context, documents, and status.
  - Multi-step **Request Preparation** workflow with order selection gating, enriched preparation details, and guided submission readiness.
  - **Document Management** and verification checklist pages.
  - **Missing Information**, **AI Document Check**, **AI Review**, **Human Review**, **SLA**, **Submission**, and **Payer Responses** workflow screens.
- Added route-level loading and error states across Authorization Staff views for a resilient user experience.

### 4. Hospital Authorization Staff Backend & Workflow Engineering
- Implemented the full **Authorization Staff backend integration** bridging Snowflake analytical records and Supabase operational storage.
- Authored and hardened database migrations for Authorization Staff tables and patient document relationships.
- Built the end-to-end **prior authorization workflow**, covering rule evaluation, submission routing, duplicate-check ordering, doctor encounter integration, and submission table deduplication.
- Extended queue, request details, and doctor submission handling to support live application authorization requests seamlessly.
- Added patient **document management** APIs and connected staff workflows directly with the payer portal.

### 5. AI-Assisted Authorization Workflows
- Built backend AI endpoints and service logic for three core Authorization Staff capabilities:
  - **AI Document Check** (evaluating completeness, matched criteria, and readiness status).
  - **AI Missing Information Suggestions** (identifying gaps and recommending needed clinical documents).
  - **AI Pre-Submission Review** (generating structured review insights before sending requests to payers).
- Integrated **xAI Grok** with dynamic deterministic clinical fallback logic so users always receive consistent guidance.
- Connected all three AI capabilities directly into the corresponding frontend workflow screens.

### 6. End-to-End Clinical Document & Missing-Information Lifecycle
- Designed **stateless storage** in Snowflake for missing-information requests and clinical documents so records stay consistent across all user sessions and portals.
- Added **document upload capabilities** in Request Preparation, Request Details, and Doctor fulfillment screens, and ensured uploaded documents are dynamically loaded and displayed in the **Payer Portal** from both Supabase and Snowflake.
- Implemented **signed document URL generation** and in-app clinical **document viewing** on the Authorization Staff Documents and Request Details pages.
- Corrected checklist verification states for unuploaded documents and ensured doctors only see required PA document requests when explicitly triggered by Authorization Staff.
- Updated UI behavior to hide upload/attach controls once a request is already submitted and removed hardcoded placeholder clinical notes and referral cards in favor of real data.

### 7. Cross-Portal Synchronization & Live Notifications
- Built live synchronization of **payer decision statuses** (approved, denied, pending) and authorization numbers into the Authorization Staff queue, submissions table, and cross-portal notification streams.
- Optimized and **cached notification synchronization** to prevent Snowflake connection pool saturation during frequent polling.
- Implemented **current-day filtering** and **newest-first chronological sorting** across backend and frontend notifications.
- Added **scrollable notification dropdowns and dashboard feeds** with custom styling and resolved infinite re-render and state-stability issues.

### 8. Production Readiness, Routing & Quality Fixes
- Resolved deployment and reverse-proxy routing issues across the Hospital, Customer, Payer, and Notification modules, including eliminating incorrect base-path prefixes and adding comprehensive route aliases.
- Replaced hardcoded local development URLs on the Customer and Payer portals with dynamic API base URL resolution to eliminate cross-origin loopback blocking in production.
- Fixed deployed Payer Portal data-loading failures by strengthening URL resolution, request rewrites, safe identifier generation, and read-only fallback handling.
- Resolved client-side queue filtering bugs, continuous loading loops, duplicate analytics identifiers, and invalid configuration issues.
- Increased queue page size capacity to ensure full visibility of requests, added searchable dropdown selectors, prioritized recent doctor PA requests at the top, and aligned request body size limits between production needs and automated test suite compatibility.

---

## Key Learnings & Internship Takeaways

- **Full-Stack Enterprise Architecture:** Gained hands-on experience structuring and delivering production-grade backend and frontend applications using layered and feature-based patterns.
- **Healthcare Domain Knowledge:** Deepened understanding of real-world prior authorization lifecycles, clinical documentation compliance, payer-provider workflows, and multi-role operational coordination.
- **Cloud Data Engineering & Dual Persistence:** Learned how to combine an enterprise cloud data warehouse (Snowflake) with an operational database and object storage platform (Supabase), including connection pool optimization and caching strategies.
- **Applied AI in Enterprise Workflows:** Designed practical AI-assisted verification and review features with structured responses and safe deterministic fallbacks.
- **Cross-Portal State Synchronization:** Engineered reliable event and status propagation between Doctor, Authorization Staff, Payer, and Revenue Management experiences.
- **Production Debugging & Deployment Resilience:** Developed strong troubleshooting skills across reverse proxies, CORS, ingress routing, environment-specific configurations, signed file URLs, and automated test compatibility.

---

**Submitted by:** Ambati Abhinay
