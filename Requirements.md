# Introduction

## Purpose
HireMeMaybe is a dedicated employment platform designed specifically to serve students in the Software and Knowledge Engineering (SKE) and Computer Engineering (CPE) programs at Kasetsart University (KU). The system's purpose is to centralize job and internship opportunities tailored to these students, ensuring relevance, quality, and safety through verified postings, while supporting collaboration between students, companies, and administrators.

## Intended Audience
- CPSK (Student / alumni)
- Corporate Partners / Employers
- Administrators
- Visitor with @ku.th email

## Product Scope
The platform will provide a centralized portal where verified companies can post targeted job and internship opportunities. It will allow KU SKE and CPE students to search, filter, and apply for roles that match their technical specializations and interests. The system will include features for company profile branding, postings verification, and reporting mechanisms to maintain trustworthiness and safety. Visitors must be in a KU organization to access the system and will only be able to browse, view, and report job posts but unable to apply for any job at all.

## Definitions and Acronyms
- KU: Kasetsart University
- SKE: Software and Knowledge Engineering
- CPE: Computer Engineering
- CPSK: Referred to both CPE and SKE
- Admin: System administrators responsible for verification and management
- Company Profile: A dedicated page describing a company, including branding, dashboard, phone, and email
- Verified Company: Entities who have passed the admin's validation checks
- @ku.th: KU organization email

# Overall Description

## User Role
- CPSK: Students or alumni seeking relevant employment opportunities.
- Company Representatives: HR or recruitment personnel from verified companies recruiting CPSK by posting jobs.
- Admins: Staff responsible for verifying and moderating content.
- Visitor: People in KU organization who wish to observe content.

## Assumptions and Dependencies
- Students and companies will provide accurate information for verification.
- Admins will regularly monitor and manage the platform.
- Users have internet access and basic digital skills.
- Employers will follow KU’s job posting policies.
- KU will provide access to required systems (e.g., authentication).

# System Features and Requirements

## Functional Requirements
1. User Registration & Authentication
    - When a visitor tries to login as CPSK or Visitor, the system shall allow only @ku.th email to login or register.
    - The system shall provide a registration form for each role when a visitor tries to login for the first time (except for Visitor role).
2. Job Posting & Management
    - Companies shall be able to create, edit, and delete job postings.
    - Job posts shall be tagged with technical categories such as frontend development, backend development, AI/ML, cybersecurity, data science, DevOps, etc.
    - CPSK shall be able to apply for jobs in job posts.
3. Job Search & Filtering
    - Users shall be able to search for jobs and apply filters based on tag, salary, experience level, industry, date post, location, and job type (internship / full-time / part-time).
    - The system shall allow keyword search within job title, and company names.
4. Company Profile
    - Companies shall have dedicated profile pages including logo, banner, and company description.
    - Company profiles shall be visible to all users.
5. Verification and Trust Mechanism
    - Users shall have the ability to report suspicious or inappropriate activity or account.
    - Admins shall be notified of reports and have tools to investigate, remove flagged content, and moderate if necessary.

## Non-Functional Requirements
1. Performance
    - Job search results shall load within 3 seconds under normal load.
2. Security
    - Authentication shall ensure only authorized users access restricted functionalities.
    - All user data shall be securely stored and comply with KU data privacy policies.
3. Usability
    - The platform shall provide an intuitive user interface accessible from desktops (macOS, Window, and some Linux distro)
    - Filters and search should enable students to quickly locate relevant jobs.

## External Interface Requirements
1. User Interfaces
    - Student dashboard: view, filter, and apply to jobs; view application history
    - Company dashboard: manage profile, post jobs, view applicants
    - Admin dashboard: verify companies, review and approve job posts, manage reports
2. Hardware Interfaces
    - Accessible via standard web browsers on desktop