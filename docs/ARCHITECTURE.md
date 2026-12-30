\# Placement.pk — Technical Design Document (TDD/RFC)



\*\*Project:\*\* Placement Job Portal  

\*\*Task:\*\* PK-FS-W1-01  

\*\*Document Type:\*\* Technical Design Document / RFC  

\*\*Technology Stack:\*\* Laravel, Vue 3, Inertia.js, Tailwind CSS, MySQL  

\*\*Duration:\*\* 6 Weeks  

\*\*Status:\*\* Proposed Technical Design



\---



\# 1. Project Overview



Placement.pk is a web-based job placement platform connecting candidates with employers. Candidates can create professional profiles, search opportunities, and submit applications. Employers can manage companies, publish opportunities, and review applications. Administrators oversee users, platform content, permissions, and system activity.



\## 1.1 Project Objectives



\- Provide centralized candidate and employer management.

\- Enable opportunity publishing and discovery.

\- Support secure job application workflows.

\- Implement role-based access control (RBAC).

\- Maintain normalized and consistent database records.

\- Provide notifications and administrative monitoring.

\- Establish a scalable and maintainable architecture.



\## 1.2 Scope Classification



\- \*\*Mandatory:\*\* Essential functionality required for the initial release.

\- \*\*Stretch:\*\* Additional functionality planned after core features are stable.



\# 2. Requirement Analysis — 12 Business Modules



\## Module 1: Authentication and User Management



\*\*Mandatory\*\*

\- Candidate: Register, log in, log out, and manage account details.

\- Employer: Register and securely access employer functionality.

\- Admin: Manage user accounts and account statuses.



\*\*Stretch\*\*

\- Social login and multi-factor authentication.



\## Module 2: Candidate Profile Management



\*\*Mandatory\*\*

\- Candidate: Create, view, and update personal and professional profiles.

\- Employer: View permitted candidate information.

\- Admin: Review and moderate reported profiles.



\*\*Stretch\*\*

\- Resume parsing and profile completeness scoring.



\## Module 3: Employer and Company Management



\*\*Mandatory\*\*

\- Employer: Create and update company information.

\- Candidate: View company profiles.

\- Admin: Verify, approve, suspend, or reject companies.



\*\*Stretch\*\*

\- Multiple employer accounts under one company.



\## Module 4: Opportunity Management



\*\*Mandatory\*\*

\- Employer: Create, edit, publish, and close job opportunities.

\- Candidate: View available opportunities.

\- Admin: Review and moderate inappropriate listings.



\*\*Stretch\*\*

\- Scheduled publishing and featured opportunities.



\## Module 5: Skills Management



\*\*Mandatory\*\*

\- Candidate: Select skills from the platform's skill catalogue.

\- Employer: Define required skills for opportunities.

\- Admin: Create, update, and remove skill categories.



\*\*Stretch\*\*

\- Skill recommendations and proficiency assessments.



\## Module 6: Opportunity Search and Filtering



\*\*Mandatory\*\*

\- Candidate: Search and filter opportunities by title, location, company, and skills.

\- Employer: View opportunities created by their company.

\- Admin: Monitor opportunity listings.



\*\*Stretch\*\*

\- Personalized recommendations and advanced search ranking.



\## Module 7: Job Application Management



\*\*Mandatory\*\*

\- Candidate: Apply to an opportunity and view submitted applications.

\- Employer: View applications received for their opportunities.

\- Admin: Monitor application records.



\*\*Stretch\*\*

\- Resume matching and bulk application management.



\## Module 8: Application Status and Tracking



\*\*Mandatory\*\*

\- Candidate: Track application status.

\- Employer: Update application status.

\- Admin: Audit application status changes.



\*\*Stretch\*\*

\- Automated interview scheduling and candidate pipeline analytics.



\## Module 9: Notifications Management



\*\*Mandatory\*\*

\- Candidate: Receive application and account notifications.

\- Employer: Receive new application notifications.

\- Admin: Receive important platform alerts.



\*\*Stretch\*\*

\- Email, SMS, and real-time push notifications.



\## Module 10: Dashboards and Reporting



\*\*Mandatory\*\*

\- Candidate: View application statistics and recent activity.

\- Employer: View published opportunities and application summaries.

\- Admin: View user, company, opportunity, and application statistics.



\*\*Stretch\*\*

\- Advanced analytics and downloadable reports.



\## Module 11: Administration and Moderation



\*\*Mandatory\*\*

\- Admin: Manage users, companies, opportunities, and reported content.

\- Candidate: Report suspicious opportunities or companies.

\- Employer: Respond to moderation requests concerning their listings.



\*\*Stretch\*\*

\- Automated fraud detection and moderation recommendations.



\## Module 12: Activity Logging and Audit Management



\*\*Mandatory\*\*

\- Candidate: View relevant account activity.

\- Employer: Maintain records of important company and opportunity actions.

\- Admin: Review platform-wide audit logs.



\*\*Stretch\*\*

\- Advanced audit analytics and automated suspicious-activity detection.



\# 3. Database Design — 3NF



\## 3.1 Database Design Principles



The database follows Third Normal Form (3NF):



1\. Each table has a primary key.

2\. Each field contains a single atomic value.

3\. Non-key attributes depend on the entire primary key.

4\. Repeating groups are separated into related tables.

5\. Many-to-many relationships use junction tables.

6\. User, company, opportunity, and application information is stored separately to minimize duplication.



\## 3.2 Core Tables



\### 1. users



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| name | VARCHAR(150) | NOT NULL |

| email | VARCHAR(255) | UNIQUE, NOT NULL |

| password | VARCHAR(255) | NOT NULL |

| email\_verified\_at | TIMESTAMP | NULL |

| status | VARCHAR(30) | NOT NULL |

| created\_at | TIMESTAMP | |

| updated\_at | TIMESTAMP | |



\### 2. candidate\_profiles



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| user\_id | BIGINT | FK → users.id, UNIQUE |

| phone | VARCHAR(30) | NULL |

| location | VARCHAR(150) | NULL |

| professional\_summary | TEXT | NULL |

| resume\_path | VARCHAR(255) | NULL |

| experience\_years | DECIMAL(4,1) | DEFAULT 0 |

| created\_at | TIMESTAMP | |

| updated\_at | TIMESTAMP | |



\### 3. companies



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| name | VARCHAR(200) | NOT NULL |

| email | VARCHAR(255) | UNIQUE |

| website | VARCHAR(255) | NULL |

| description | TEXT | NULL |

| location | VARCHAR(150) | NULL |

| verification\_status | VARCHAR(30) | NOT NULL |

| created\_at | TIMESTAMP | |

| updated\_at | TIMESTAMP | |



\### 4. opportunities



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| company\_id | BIGINT | FK → companies.id |

| created\_by | BIGINT | FK → users.id |

| title | VARCHAR(200) | NOT NULL |

| description | TEXT | NOT NULL |

| location | VARCHAR(150) | NULL |

| employment\_type | VARCHAR(50) | NOT NULL |

| salary\_min | DECIMAL(12,2) | NULL |

| salary\_max | DECIMAL(12,2) | NULL |

| status | VARCHAR(30) | NOT NULL |

| application\_deadline | DATE | NULL |

| created\_at | TIMESTAMP | |

| updated\_at | TIMESTAMP | |



\### 5. skills



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| name | VARCHAR(100) | UNIQUE, NOT NULL |

| category | VARCHAR(100) | NULL |

| created\_at | TIMESTAMP | |

| updated\_at | TIMESTAMP | |



\### 6. opportunity\_skill



| Column | Type | Constraint |

|---|---|---|

| opportunity\_id | BIGINT | PK, FK → opportunities.id |

| skill\_id | BIGINT | PK, FK → skills.id |



\*\*Composite primary key:\*\* (opportunity\_id, skill\_id)



\### 7. candidate\_skill



| Column | Type | Constraint |

|---|---|---|

| candidate\_profile\_id | BIGINT | PK, FK → candidate\_profiles.id |

| skill\_id | BIGINT | PK, FK → skills.id |

| proficiency\_level | VARCHAR(30) | NULL |



\*\*Composite primary key:\*\* (candidate\_profile\_id, skill\_id)



\### 8. applications



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| candidate\_profile\_id | BIGINT | FK → candidate\_profiles.id |

| opportunity\_id | BIGINT | FK → opportunities.id |

| cover\_letter | TEXT | NULL |

| status | VARCHAR(30) | NOT NULL |

| applied\_at | TIMESTAMP | NOT NULL |

| created\_at | TIMESTAMP | |

| updated\_at | TIMESTAMP | |



\*\*Critical database constraint:\*\*



`UNIQUE(candidate\_profile\_id, opportunity\_id)`



This prevents the same candidate from applying to the same opportunity more than once, even if two requests arrive simultaneously.



\### 9. application\_status\_histories



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| application\_id | BIGINT | FK → applications.id |

| changed\_by | BIGINT | FK → users.id |

| old\_status | VARCHAR(30) | NULL |

| new\_status | VARCHAR(30) | NOT NULL |

| note | TEXT | NULL |

| created\_at | TIMESTAMP | NOT NULL |



\### 10. notifications



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| user\_id | BIGINT | FK → users.id |

| type | VARCHAR(100) | NOT NULL |

| title | VARCHAR(200) | NOT NULL |

| message | TEXT | NOT NULL |

| data | JSON | NULL |

| read\_at | TIMESTAMP | NULL |

| created\_at | TIMESTAMP | |



\### 11. activity\_logs



| Column | Type | Constraint |

|---|---|---|

| id | BIGINT | PK |

| user\_id | BIGINT | FK → users.id, NULL |

| action | VARCHAR(100) | NOT NULL |

| entity\_type | VARCHAR(100) | NULL |

| entity\_id | BIGINT | NULL |

| ip\_address | VARCHAR(45) | NULL |

| metadata | JSON | NULL |

| created\_at | TIMESTAMP | NOT NULL |



\# 4. ERD — Entity Relationship Diagram



```mermaid

erDiagram

&#x20;   USERS ||--o| CANDIDATE\_PROFILES : has

&#x20;   USERS ||--o{ OPPORTUNITIES : creates

&#x20;   USERS ||--o{ NOTIFICATIONS : receives

&#x20;   USERS ||--o{ ACTIVITY\_LOGS : generates

&#x20;   USERS ||--o{ APPLICATION\_STATUS\_HISTORIES : changes



&#x20;   COMPANIES ||--o{ OPPORTUNITIES : publishes



&#x20;   CANDIDATE\_PROFILES ||--o{ CANDIDATE\_SKILL : possesses

&#x20;   SKILLS ||--o{ CANDIDATE\_SKILL : belongs\_to



&#x20;   OPPORTUNITIES ||--o{ OPPORTUNITY\_SKILL : requires

&#x20;   SKILLS ||--o{ OPPORTUNITY\_SKILL : belongs\_to



&#x20;   CANDIDATE\_PROFILES ||--o{ APPLICATIONS : submits

&#x20;   OPPORTUNITIES ||--o{ APPLICATIONS : receives



&#x20;   APPLICATIONS ||--o{ APPLICATION\_STATUS\_HISTORIES : tracks

```



\## 4.1 Relationship Summary



\- One user can have one candidate profile.

\- One company can publish multiple opportunities.

\- One employer can create multiple opportunities.

\- Candidates and skills have a many-to-many relationship.

\- Opportunities and skills have a many-to-many relationship.

\- One candidate can submit multiple applications.

\- One opportunity can receive multiple applications.

\- One application can have multiple status history records.

\- One user can receive multiple notifications.

\- One user can generate multiple activity log records.



\# 5. Indexing and Query Optimization



\## 5.1 Candidate Search Indexes



| Table | Index | Purpose |

|---|---|---|

| users | UNIQUE(email) | Fast account lookup |

| candidate\_profiles | UNIQUE(user\_id) | Profile lookup |

| candidate\_profiles | INDEX(location) | Location filtering |

| candidate\_profiles | INDEX(experience\_years) | Experience filtering |

| candidate\_skill | INDEX(skill\_id, candidate\_profile\_id) | Skill-based candidate search |



\## 5.2 Opportunity Filtering Indexes



| Table | Index | Purpose |

|---|---|---|

| opportunities | INDEX(status, created\_at) | Active opportunity listings |

| opportunities | INDEX(company\_id, status) | Company opportunity filtering |

| opportunities | INDEX(location, status) | Location-based search |

| opportunities | INDEX(employment\_type, status) | Employment filtering |

| opportunities | INDEX(application\_deadline, status) | Deadline filtering |

| opportunity\_skill | INDEX(skill\_id, opportunity\_id) | Skill-based opportunity search |



\## 5.3 Application Indexes



| Table | Index | Purpose |

|---|---|---|

| applications | UNIQUE(candidate\_profile\_id, opportunity\_id) | Prevent duplicate applications |

| applications | INDEX(opportunity\_id, status) | Employer application filtering |

| applications | INDEX(candidate\_profile\_id, applied\_at) | Candidate application history |

| application\_status\_histories | INDEX(application\_id, created\_at) | Application tracking |



\## 5.4 Query Optimization Strategy



\- Use database pagination for large result sets.

\- Eager-load related companies and skills.

\- Select only required columns.

\- Avoid N+1 query problems.

\- Use indexed filters for common search operations.

\- Cache frequently accessed skill categories.

\- Review slow queries before introducing additional indexes.



\# 6. Role-Based Access Control (RBAC)



\## 6.1 Roles



1\. Candidate

2\. Employer

3\. Admin



\## 6.2 Permission Matrix



| Functionality | Candidate | Employer | Admin |

|---|---|---|---|

| Manage own profile | Yes | No | All users |

| Manage company | No | Own company | All companies |

| Create opportunities | No | Own company | Moderate |

| View opportunities | Yes | Yes | Yes |

| Apply for opportunities | Yes | No | No |

| View applications | Own | Own opportunities | All |

| Update application status | No | Own opportunities | Audit |

| Manage skills | No | No | Yes |

| Receive notifications | Own | Own | Own |

| View activity logs | Own activity | Own activity | All |

| Manage users | No | No | Yes |

| Moderate content | Report only | Own listings | Yes |



\## 6.3 Authorization Rules



\- Candidates can only update their own profiles.

\- Candidates cannot access another candidate's applications.

\- Employers can only manage opportunities belonging to their authorized company.

\- Employers cannot modify another company's opportunities.

\- Employers can only review applications submitted to their own opportunities.

\- Admin permissions must be explicitly defined and audited.

\- Unauthorized actions return HTTP 403.



\## 6.4 Laravel Implementation



Use Laravel Policies for resource authorization:



\- `CandidateProfilePolicy`

\- `CompanyPolicy`

\- `OpportunityPolicy`

\- `ApplicationPolicy`



Use middleware for authentication and role-level access restrictions.



For a future multi-role system, introduce normalized `roles` and `user\_roles` tables rather than relying on a hard-coded role column.



\# 7. System Architecture Overview



\## 7.1 Technology Layers



\*\*Frontend\*\*

\- Vue 3

\- Inertia.js

\- Tailwind CSS

\- Reusable Vue components



\*\*Backend\*\*

\- Laravel controllers

\- Form Request validation

\- Laravel Policies

\- Service classes

\- Queued Jobs



\*\*Database\*\*

\- MySQL

\- Normalized relational schema

\- Foreign keys and indexes



\*\*API\*\*

\- Versioned REST endpoints under `/api/v1`



\## 7.2 Request Flow



```text

User Browser

&#x20;    |

&#x20;    v

Vue 3 Pages / Components

&#x20;    |

&#x20;    v

Inertia Web Routes

&#x20;    |

&#x20;    v

Laravel Middleware

&#x20;    |

&#x20;    v

Form Request Validation

&#x20;    |

&#x20;    v

Laravel Policies

&#x20;    |

&#x20;    v

Controller

&#x20;    |

&#x20;    v

Service Classes

&#x20;    |

&#x20;    v

MySQL Database

&#x20;    |

&#x20;    v

Queued Jobs

&#x20;    |

&#x20;    v

Notifications / Email

```



\## 7.3 Inertia Web Routes



Inertia routes will serve authenticated web pages without requiring a separate frontend API for every page.



Examples:



\- `/dashboard`

\- `/opportunities`

\- `/opportunities/{id}`

\- `/applications`

\- `/employer/opportunities`

\- `/admin/users`



\## 7.4 Versioned REST API



API routes will use the `/api/v1` prefix.



Examples:



\- `GET /api/v1/opportunities`

\- `GET /api/v1/opportunities/{id}`

\- `POST /api/v1/applications`

\- `GET /api/v1/applications`

\- `PATCH /api/v1/applications/{id}/status`



Use Laravel authentication middleware, request validation, and Policies for protected API operations.



\## 7.5 Service Classes



Business logic will be separated from controllers.



Examples:



\- `OpportunityService`

\- `ApplicationService`

\- `CandidateProfileService`

\- `CompanyService`

\- `NotificationService`



\## 7.6 Queued Jobs



Background processing will handle:



\- Application confirmation emails.

\- Employer notifications.

\- Candidate status notifications.

\- Scheduled opportunity deadline checks.

\- Report generation.



Queue failures will be logged and retried according to configured policies.



\## 7.7 Vue 3 Page Components



Suggested structure:



```text

resources/js/

├── Components/

├── Composables/

├── Layouts/

└── Pages/

&#x20;   ├── Candidate/

&#x20;   ├── Employer/

&#x20;   └── Admin/

```



Reusable components will include forms, tables, filters, status badges, navigation, and notification panels.



\# 8. Security and Validation Strategy



\- Validate all incoming data through Laravel Form Requests.

\- Hash passwords securely.

\- Enforce authorization through Policies.

\- Protect against CSRF on web requests.

\- Validate uploaded resumes and restrict file types and sizes.

\- Prevent duplicate applications using database-level unique constraints.

\- Store secrets only in environment variables.

\- Exclude `.env`, `vendor/`, and `node\_modules/` from Git.

\- Restrict access to activity logs.

\- Use database transactions for multi-step application operations.

\- Rate-limit sensitive authentication and application endpoints.



\# 9. Six-Week Technical Implementation Plan



\## Week 1 — Project Bootstrap



\*\*Deliverables\*\*

\- Laravel environment setup.

\- Vue 3, Inertia.js, and Tailwind integration.

\- GitHub repository and branching strategy.

\- README and Pull Request template.

\- Initial architecture documentation.



\*\*Risks\*\*

\- Environment configuration errors.

\- Dependency compatibility issues.



\*\*Synthetic Dataset\*\*

\- Prepare sample user roles and basic skill categories.



\## Week 2 — Database and Authentication



\*\*Deliverables\*\*

\- Implement core migrations.

\- Configure authentication.

\- Create candidate profiles and company models.

\- Establish database relationships.

\- Implement initial RBAC.



\*\*Risks\*\*

\- Incorrect relationships.

\- Duplicate or inconsistent user records.



\*\*Synthetic Dataset\*\*

\- 50 candidates, 10 employers, and 5 companies.



\## Week 3 — Opportunity and Skills Management



\*\*Deliverables\*\*

\- Opportunity CRUD operations.

\- Skills catalogue.

\- Candidate skill mapping.

\- Opportunity skill mapping.

\- Search and filtering.



\*\*Risks\*\*

\- Inefficient filtering queries.

\- Missing database indexes.



\*\*Synthetic Dataset\*\*

\- 100 opportunities and 30 skills.



\## Week 4 — Applications and Tracking



\*\*Deliverables\*\*

\- Application submission workflow.

\- Duplicate application prevention.

\- Application status updates.

\- Status history.

\- Employer application management.



\*\*Risks\*\*

\- Concurrent duplicate submissions.

\- Unauthorized application access.



\*\*Synthetic Dataset\*\*

\- 200 applications with varied statuses.



\## Week 5 — Notifications and Administration



\*\*Deliverables\*\*

\- Notification system.

\- Admin dashboard.

\- Company and opportunity moderation.

\- Activity logging.

\- Basic reporting.



\*\*Risks\*\*

\- Failed queued jobs.

\- Excessive database queries.



\*\*Synthetic Dataset\*\*

\- Notification records, audit events, and moderation examples.



\## Week 6 — Testing and Release Preparation



\*\*Deliverables\*\*

\- PHPUnit/Pest feature tests.

\- API verification using Postman.

\- GitHub Actions CI workflow.

\- Security and authorization testing.

\- Production build verification.

\- Documentation and final review.



\*\*Risks\*\*

\- Uncovered edge cases.

\- Deployment configuration errors.



\*\*Synthetic Dataset\*\*

\- Complete integrated test dataset with valid and invalid scenarios.



\# 10. Synthetic Dataset Strategy



Synthetic data will be used for development and testing without exposing real personal information.



| Entity | Planned Records |

|---|---:|

| Candidates | 50 |

| Employers | 10 |

| Companies | 5 |

| Opportunities | 100 |

| Skills | 30 |

| Applications | 200 |

| Notifications | 100 |

| Activity Logs | 300 |



Dataset requirements:



\- Use fictional names and email addresses.

\- Generate valid foreign-key relationships.

\- Include different opportunity statuses.

\- Include applications with different tracking statuses.

\- Include candidates with multiple skills.

\- Include companies with different verification states.

\- Include duplicate application attempts for testing database constraints.



\# 11. Testing and Acceptance Criteria



\## 11.1 Database Acceptance



\- All core tables have primary keys.

\- Foreign keys maintain referential integrity.

\- Unique constraints prevent duplicate records.

\- Many-to-many relationships use junction tables.

\- Database schema follows 3NF principles.



\## 11.2 Application Acceptance



\- Candidates can register and manage profiles.

\- Employers can manage authorized company opportunities.

\- Candidates can search and filter opportunities.

\- Candidates can submit applications.

\- Employers can update application statuses.

\- Users can access only authorized resources.

\- Notifications are generated for relevant events.



\## 11.3 Duplicate Application Prevention



The database must enforce:



```sql

ALTER TABLE applications

ADD CONSTRAINT unique\_candidate\_opportunity

UNIQUE (candidate\_profile\_id, opportunity\_id);

```



The application service should handle duplicate-key exceptions and return a clear validation response.



\## 11.4 Performance Acceptance



\- Common opportunity filters use appropriate indexes.

\- Candidate skill searches use indexed junction-table lookups.

\- Pagination is enabled.

\- Eager loading prevents N+1 queries.

\- Slow queries are reviewed during testing.



\## 11.5 CI Acceptance



GitHub Actions should verify:



\- Composer dependency installation.

\- PHP application tests.

\- Database migration execution.

\- npm dependency installation.

\- Vite production build.



\# 12. Delivery Milestones



| Milestone | Target |

|---|---|

| M1: Project Bootstrap | Week 1 |

| M2: Database and Authentication | Week 2 |

| M3: Opportunity Management | Week 3 |

| M4: Application Workflow | Week 4 |

| M5: Notifications and Administration | Week 5 |

| M6: Testing and Release Preparation | Week 6 |



\# 13. Risks and Mitigation



| Risk | Mitigation |

|---|---|

| Duplicate applications | Database composite unique constraint |

| Unauthorized access | Laravel Policies and middleware |

| Invalid user input | Form Request validation |

| Slow opportunity searches | Composite indexes and pagination |

| Failed notifications | Queued jobs and retry handling |

| Data inconsistency | Foreign keys and transactions |

| Secret exposure | Environment variables and Git exclusions |

| Regression defects | Automated tests and CI |



\# 14. Future Enhancements



\- Resume parsing.

\- AI-powered opportunity recommendations.

\- Advanced employer analytics.

\- Interview scheduling.

\- Email and SMS integrations.

\- Multi-company employer accounts.

\- Advanced fraud detection.



\# 15. Conclusion



This technical design establishes a modular foundation for Placement.pk. It defines the business requirements, normalized database structure, role-based permissions, application architecture, implementation milestones, and acceptance criteria.



The initial release prioritizes secure authentication, candidate and employer management, opportunity discovery, and application tracking. Stretch features will be considered after mandatory functionality is implemented, tested, and reviewed.



\*\*Document Status:\*\* Proposed — Subject to Product Manager and Senior Engineer Review.

