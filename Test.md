# System & Functional Test Cases (from SRS)

This document maps system features and functional requirements from the SRS to executable test cases. Each test case is initially marked as `Not tested` in the `Actual Result` and `Status` columns.



**Authentication & Authorization**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-01 | User registration and login (Auth) | 1) Call Register endpoint with valid user data; 2) Verify user created in DB; 3) Call Login endpoint with credentials | {"email":"user@example.com","username":"MyUsername","password":"P@ssw0rd","role":"cpsk"} | 1) Registration returns 201; 2) DB contains new user record; 3) Login returns 200 and JWT token | Not tested | Not tested |
| TC-02 | Authorization enforcement (protected endpoints) | 1) Call a protected endpoint (e.g., create jobpost) without Authorization header; 2) Repeat with invalid token | n/a | 1) Request without header returns 400/401; 2) Invalid token returns 401 | Not tested | Not tested |
| TC-03 | Role-based access control (Company-only) | 1) Login as CPSK user; 2) Call CreateJobPost endpoint | CPSK user token, valid jobpost JSON | 403 Forbidden (CPSK cannot create job posts) | Not tested | Not tested |
| TC-04 | Session/token expiration handling | 1) Use expired JWT token to call protected endpoints | Expired token | 401 Unauthorized; message indicates token expired | Not tested | Not tested |

**Job Posting Management**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-05 | Create job post (Company verified) | 1) Login as verified Company user; 2) POST /jobpost with valid body | Valid jobpost JSON (title, description, tags, salary) | 201 Created; returned JobPost contains CompanyUserID and fields saved in DB | Not tested | Not tested |
| TC-06 | Create job post (Company not verified) | 1) Login as unverified Company; 2) POST /jobpost | Valid jobpost JSON | 403 Forbidden (company must be verified) | Not tested | Not tested |
| TC-07 | Get job posts with filters (search, tags, location) | 1) Create several jobposts with varied fields; 2) Call GET /jobpost with query params | Query: ?search=engineer&tag=remote&location=NY | 200 OK; results contain only matching posts; pagination/ordering works if present | Not tested | Not tested |
| TC-08 | Get job post by ID | 1) Create jobpost; 2) GET /jobpost/:id | Valid jobpost id | 200 OK with job post JSON; 404 for non-existent id | Not tested | Not tested |
| TC-09 | Edit job post (owner) | 1) Login as owning Company user; 2) PATCH /jobpost/:id with updated fields | Partial JSON update | 200 OK; DB shows updated fields; protected fields unchanged | Not tested | Not tested |
| TC-10 | Delete job post (owner or admin) | 1) Login as owner; 2) DELETE /jobpost/:id | Jobpost id | 200 OK; DB record removed or marked deleted | Not tested | Not tested |
| TC-11 | Search and sort behavior verification | 1) Create varied job posts; 2) Query with desc param (true or leave empty for desc/false for asc) and verify ordering | desc=true on post_time | 200 OK; result ordering matches sort param | Not tested | Not tested |

**Applications**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-12 | Apply to job post (CPSK) | 1) Login as CPSK; 2) POST /application with valid application body referencing post_id | Valid application JSON body | 201 Created; application record created with status Pending; CPSK id linked | Not tested | Not tested |
| TC-13 | Prevent duplicate application | 1) Create application for CPSK+post; 2) Re-submit same application | Same as TC-12 | 400 Bad Request or relevant error indicating duplicate | Not tested | Not tested |
| TC-14 | Data integrity: foreign key constraints | 1) Submit application with non-existent post_id or resume_id | {"post_id":99999,"resume_id":99999} | 400 Bad Request or 500 with FK constraint message depending on implementation; no orphan records created | Not tested | Not tested |
| TC-15 | Concurrency: simultaneous applications | 1) From two threads, attempt to create application for same CPSK and same post at same time | Same as TC-12 executed concurrently | One request succeeds, other receives duplicate application error or is rejected; DB consistency preserved | Not tested | Not tested |

**File Handling (Resumes, Logos, Banners)**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-16 | Resume upload (CPSK) — validation | 1) Login as CPSK; 2) POST /cpsk/profile/resume with a .pdf file under size limit; 3) Try .exe or oversized file | valid small PDF; invalid .exe; oversized file (>10MB) | Valid PDF: 200 OK, file bytes saved; .exe: 415 Unsupported; oversized: 413 Payload Too Large | Not tested | Not tested |
| TC-17 | Company logo/banner upload — validation | 1) Login as Company; 2) POST company/profile/logo and POST company/profile/banner with allowed image types (.jpg/.png); 3) Send wrong type | small .png; .txt file | Allowed: 200 OK and DB updated; wrong type: 415 Unsupported | Not tested | Not tested |
| TC-18 | Download file (resume/logo) | 1) GET /file/:id with valid file id | existing file id | 200 OK; Response contains proper Content-Type, Content-Length and bytes match stored content | Not tested | Not tested |

**Reporting & Moderation**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-19 | Create user report (report a user) | 1) Login as a user; 2) POST /report/user with target user id and reason | {"reported_id":"<uuid>","reason":"harassment"} | 201 Created; report persisted with ReporterID and target id | Not tested | Not tested |
| TC-20 | Create post report (report a job post) | 1) Login as a user; 2) POST /report/post with post id and reason | {"reported_id":<post_id>,"reason":"spam"} | 201 Created; report persisted referencing job post | Not tested | Not tested |
| TC-21 | Admin: Get reports and filter by status | 1) Login as Admin; 2) GET /report?status=pending | status=pending | 200 OK; returned list contains only pending reports | Not tested | Not tested |
| TC-22 | Admin: Update report status (resolve/reject) | 1) Login as Admin; 2) PATCH /report/:type/:id with status resolved and optional note | {"status":"resolved","admin_note":"valid"} | 200 OK; report status updated in DB; any side effects (punishment) applied per SRS | Not tested | Not tested |

**Company & CPSK Profiles**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-23 | Company AI verification request | 1) Login as Company; 2) POST /company/ai-verify; mock AI to return verify/reject/error cases | no body | 200 OK with ai_decision, reasoning and confidence when AI responds; DB VerifiedStatus updated accordingly; 500 on AI error | Not tested | Not tested |
| TC-24 | Edit CPSK profile — field validation | 1) Login as CPSK; 2) PATCH /cpsk/profile with partial fields and unknown fields | {"first_name":"New Name","unknown_field":"x"} | Known fields updated; unknown_field triggers 400 if DisallowUnknownFields enabled | Not tested | Not tested |
| TC-25 | Get CPSK profile with associations | 1) Login as CPSK; 2) GET /cpsk/myprofile | n/a | 200 OK; Response includes resume(s), applications, and basic user info | Not tested | Not tested |
| TC-26 | Edit company profile — access control | 1) Login as non-company; 2) PATCH /company/profile | valid company patch JSON | 403 Forbidden (only company user may edit their profile) | Not tested | Not tested |

**Admin Punishment**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-27 | Punish user (admin) — ban/suspend | 1) Login as Admin; 2) PUT /punish/:user_id with target user id and type=ban/suspend | {"type":"ban","end":"2026-01-01T00:00:00Z"} | 200 OK; punishment record created; user account access blocked according to type/duration | Not tested | Not tested |
| TC-28 | Remove punishment record (admin) | 1) Login as Admin; 2) DELETE /punish/:user_id | user id with punishment | 200 OK; punishment removed; user access restored if applicable | Not tested | Not tested |

**Validation & Error Handling**

| Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-29 | Input validation: unknown JSON fields cause failure | 1) Send JSON with unknown fields to endpoints that use DisallowUnknownFields | payload with extra fields | 400 Bad Request with descriptive message | Not tested | Not tested |
| TC-30 | Error handling: simulate DB failure | 1) Induce DB error (mock or close connection); 2) Call a simple endpoint | n/a | 500 Internal Server Error with standardized error response | Not tested | Not tested |


Notes:
- "Test Steps" are concise sequences; when implementing tests break steps into explicit assertions.
- For all tests involving authentication, use the project's test helpers for user creation and token generation where available.
- For file uploads use small fixture files for valid tests and programmatically generated content for oversized tests.