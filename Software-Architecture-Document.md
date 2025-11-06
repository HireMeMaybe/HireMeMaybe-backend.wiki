# Software Architecture Document
## HireMeMaybe Backend System

**Version:** 1.0  
**Date:** November 5, 2025  
**Project:** HireMeMaybe (Backend) 
---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architectural Goals & Constraints](#2-architectural-goals--constraints)
3. [Software Design Principles Applied](#3-software-design-principles-applied)
4. [Architectural Patterns & Styles](#4-architectural-patterns--styles)
5. [System Architecture](#5-system-architecture)
6. [Module Structure](#6-module-structure)
7. [Data Architecture](#7-data-architecture)
8. [Security Architecture](#8-security-architecture)
9. [API Design](#9-api-design)
10. [Technology Stack](#10-technology-stack)
11. [Key Design Decisions](#11-key-design-decisions)
12. [Cross-Cutting Concerns](#12-cross-cutting-concerns)
13. [Future Improvements & Recommendations](#13-future-improvements--recommendations)


## 1. System Overview

### 1.1 Business Context
HireMeMaybe is an employment platform connecting Kasetsart University CPSK students with potential employers. The backend provides:

- User authentication and authorization (OAuth & Local)
- Job posting creation and management
- Job application submission and tracking
- Company verification system (manual and AI-assisted)
- User reporting and moderation system
- File storage for logos, banners, and resumes
- Administrative tools for platform management

### 1.2 High-Level Architecture
The system follows a **three-tier layer architecture**:
1. **Presentation Layer**: HTTP endpoints (Gin router)
2. **Business Logic Layer**: Controllers and middleware
3. **Data Layer**: PostgreSQL database with GORM ORM

### 1.3 Key Features
- Multi-role authentication (Admin, Company, CPSK, Visitor)
- OAuth 2.0 integration with Google
- Role-based access control (RBAC)
- File upload to cloud storage
- Company verification workflow
- User punishment system (ban/suspend)
- Comprehensive reporting system
- RESTful API with Swagger documentation

---

## 2. Architectural Goals & Constraints

### 2.1 Quality Goals
1. **Security**: Protect user data, ensure authenticated and authorized access
2. **Maintainability**: Clear code organization, separation of concerns
3. **Scalability**: Stateless API design, horizontal scaling capability
4. **Testability**: Unit and integration tests, isolated components
5. **Reliability**: Error handling, data validation, transaction management
6. **Performance**: Efficient database queries, optimized file handling

### 2.2 Technical Constraints
- **Language**: Go 1.24.6
- **Database**: PostgreSQL with UUID extension
- **Web Framework**: Gin
- **ORM**: GORM
- **Cloud Storage**: Google Cloud Storage
- **Deployment**: Docker containers
- **API Style**: RESTful with JSON

### 2.3 Business Constraints
- Target audience limited to Kasetsart University CPSK students
- Company verification required before posting jobs
- File size limits for uploads (10MB for images, resumes)
- Punishment system for rule violations

---

## 3. Software Design Principles Applied

## 3.1 Single Responsibility Principle (SRP)
Each module has a single, well-defined responsibility:

```go
// ✅ Each controller handles ONE domain
package jobpost
type JobPostController struct {
    DB *database.DBinstanceStruct
}
// Only handles job post operations

package company
type CompanyController struct {
    DB *database.DBinstanceStruct
}
// Only handles company profile operations
```

**Evidence:**
- Controllers decomposed by domain (`jobpost`, `company`, `admin`, `report`, etc.)
- Middleware separated by concern (`RequireAuth`, `CheckRole`, `CheckPunishment`)
- Each file focuses on specific functionality

## 3.2 Open/Closed Principle (OCP)
System is open for extension, closed for modification:

```go
// Base interface for different user types
type UserModel interface {
	GetLoginResponse(string) interface{}
	GetID() uuid.UUID
	FillGoogleInfo(uInfo GoogleUserInfo)
}

// Each user type implements interface without modifying base
type CompanyUser struct { ... }
func (c *CompanyUser) GetLoginResponse(accessToken string) interface{} { ... }

type CPSKUser struct { ... }
func (c *CPSKUser) GetLoginResponse(accessToken string) interface{} { ... }
```

**Evidence:**
- Middleware can be chained without modifying existing middleware
- New controllers added without changing existing ones
- Plugin-style architecture for authentication handlers

## 3.3 Liskov Substitution Principle (LSP)
Subtypes can replace base types without breaking functionality:

```go
// All user types implement UserModel interface
type UserModel interface {
	GetLoginResponse(string) interface{}
	GetID() uuid.UUID
	FillGoogleInfo(uInfo GoogleUserInfo)
}

// Function accepts any UserModel implementation
func (h *OauthLoginHandler) loginOrRegisterUser(userModel model.UserModel, uinfo model.GoogleUserInfo, c *gin.Context) {
    // Works with CompanyUser, CPSKUser, or VisitorUser
    userModel.FillGoogleInfo(uinfo)
    h.DB.Create(userModel)
    
    // GetLoginResponse works for any user type
    response := userModel.GetLoginResponse(token)
    c.JSON(http.StatusOK, response)
}

// Can be called with any user type
h.loginOrRegisterUser(&model.CPSKUser{}, uInfo, c)
h.loginOrRegisterUser(&model.CompanyUser{}, uInfo, c)
h.loginOrRegisterUser(&model.VisitorUser{}, uInfo, c)
```

**Evidence:**
- `CompanyUser`, `CPSKUser`, `VisitorUser` all implement `UserModel`
- `loginOrRegisterUser` works with any user type without modification
- Authentication handlers don't depend on concrete user types

## 3.4 DRY (Don't Repeat Yourself)

```go
// Middleware reused across routes
needAuth := v1.Group("")
needAuth.Use(middleware.RequireAuth(s.DB), middleware.CheckPunishment(s.DB, model.BanPunishment))

// Common error response utility
type ErrorResponse struct {
    Error string `json:"error"`
}

// Shared test utilities
package testutil
func MakeJSONRequest(...) (*httptest.ResponseRecorder, map[string]interface{}) { ... }
```

**Evidence:**
- Middleware functions reused across routes
- Shared utilities in `utilities` package
- Common test helpers in `testutil` package
- Embedded structs for shared fields (`EditableJobPostInfo`, `ReportCommon`)

## 3.5 KISS (Keep It Simple, Stupid)

```go
func (jc *JobPostController) GetPostByID(c *gin.Context) {
    postID := c.Param("id")
    
    var post model.JobPost
    if err := jc.DB.Preload("CompanyUser").First(&post, postID).Error; err != nil {
        c.JSON(http.StatusNotFound, utilities.ErrorResponse{Error: "Post not found"})
        return
    }
    
    c.JSON(http.StatusOK, post)
}
```

**Evidence:**
- Clear, readable function names
- Straightforward control flow
- Minimal nesting
- Direct error handling

## 3.6 Separation of Concerns

**Layered Organization:**
```
├── controller/   # HTTP request handling
├── middleware/   # Request processing (auth, validation)
├── model/        # Data structures and business entities
├── database/     # Data access and persistence
├── auth/         # Authentication logic
└── utilities/    # Helper functions
```

**Evidence:**
- Clear package boundaries
- Each layer has specific responsibility
- No cross-layer violations
- Business logic separated from HTTP concerns

## 3.7 Composition Over Inheritance

```go
// Base User struct with common fields
type User struct {
    ID             uuid.UUID
    Email          *string
    Username       string
    Password       string
    Role           string
    PunishmentID   *int
    Punishment     *PunishmentStruct
    ProfilePicture string
    EditableUserInfo  // Composition
}

// CPSKUser composes User rather than inheriting
type CPSKUser struct {
    UserID uuid.UUID
    User   User              // Composition - has-a relationship
    EditableCPSKInfo         // Composition
    ResumeID     *int
    Resume       File
    Applications []Application
}

// Report models use composition for shared fields
type ReportCommon struct {
    Reporter     uuid.UUID
    ReporterUser User
    Reason       string
    Status       string
}

type ReportOnUser struct {
    ID             uint
    ReportedUserID uuid.UUID
    ReportedUser   User
    ReportCommon  // Composition
}
```

**Evidence:**
- Embedded structs for shared functionality
- User relationship via composition (not inheritance)
- No deep inheritance hierarchies
- Flexible composition patterns

## 3.8 Fail Fast Principle

```go
// Validate and fail early
cloudStorageClient, err := file.NewCloudStorageClient(os.Getenv("CLOUD_STORAGE_BUCKET"))
if err != nil {
    panic("Failed to create cloud storage client: " + err.Error())
}

// Early return on validation errors
if err := c.ShouldBindJSON(&req); err != nil {
    c.JSON(http.StatusBadRequest, utilities.ErrorResponse{Error: "Invalid request body"})
    return
}
```

**Evidence:**
- Startup failures cause panic (fail fast at initialization)
- Early validation with immediate returns
- No silent failures

## 3.9 Pure Fabrication
```go
type CloudStorageClient struct {
	BucketName string
	Ctx        context.Context
	Client     *storage.Client
}

func (c *CloudStorageClient) UploadFile(objectName string, fileData io.Reader) error 
func (c *CloudStorageClient) DownloadFile(objectName string) (io.Reader, error) 
```

**Evidence:**
- Fabricted class CloudStorage Client for handling connection with google cloud storage

---

## 4. Architectural Patterns & Styles

### 4.1 Layered Architecture

The system follows a classic three-tier architecture:

```
┌─────────────────────────────────────────────────────┐
│              Presentation Layer                     │
│         (Gin Routes & HTTP Handlers)                │
│  • Route registration                               │
│  • Request/response serialization                   │
│  • HTTP status code management                      │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│              Business Logic Layer                   │
│           (Controllers & Middleware)                │
│  • Business rules enforcement                       │
│  • Data validation                                  │
│  • Authorization checks                             │
│  • File processing                                  │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│               Data Access Layer                     │
│              (GORM ORM & Database)                  │
│  • CRUD operations                                  │
│  • Query building                                   │
│  • Transaction management                           │
│  • Relationship loading                             │
└─────────────────────────────────────────────────────┘
```

### 4.2 Middleware Pattern

Request processing pipeline using chain of responsibility:

```go
// Middleware chain
needAuth := v1.Group("")
needAuth.Use(
    middleware.RequireAuth(s.DB),           // Authentication
    middleware.CheckPunishment(s.DB, ...),  // Authorization
)

// Each middleware can:
// 1. Process request
// 2. Pass to next middleware
// 3. Abort chain with error response
```

### 4.3 Dependency Injection

Dependencies injected via constructors:

```go
func NewJobPostController(db *database.DBinstanceStruct) *JobPostController {
    return &JobPostController{DB: db}
}

func NewFileController(db *database.DBinstanceStruct, storage CloudStorageClient) *FileController {
    return &FileController{
        DB:      db,
        Storage: storage,
    }
}
```
---

## 6. System Architecture

### 6.1 High-Level Component Diagram

```
┌───────────────────────────────────────────────────────────┐
│                    Client Applications                    │
│           (Web Frontend, Mobile Apps, APIs)               │
└──────────────────────────┬────────────────────────────────┘
                           │ HTTPS/JSON
                           │
┌──────────────────────────▼────────────────────────────────┐
│                  Gin Web Server                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              CORS Middleware                        │  │
│  └─────────────────────┬───────────────────────────────┘  │
│  ┌─────────────────────▼───────────────────────────────┐  │
│  │           Request Processing Pipeline               │  │
│  │  • RequireAuth     (JWT validation)                 │  │
│  │  • CheckRole       (RBAC enforcement)               │  │
│  │  • CheckPunishment (Ban/suspend check)              │  │
│  │  • SizeLimit       (File upload limits)             │  │
│  └─────────────────────┬───────────────────────────────┘  │
└────────────────────────┼───────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐ ┌───────▼──────┐ ┌──────▼───────┐
│    Auth      │ │ Controllers  │ │    File      │
│  Handlers    │ │  (Business)  │ │  Controller  │
│              │ │              │ │              │
│ • OAuth      │ │ • JobPost    │ │ • Upload     │
│ • Local      │ │ • Company    │ │ • Download   │
│ • JWT        │ │ • Admin      │ │              │
└───────┬──────┘ └───────┬──────┘ └──────┬───────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐ ┌───────▼──────┐ ┌──────▼───────┐
│  PostgreSQL  │ │  GORM ORM    │ │ Cloud Storage│
│   Database   │ │              │ │   (GCS/S3)   │
│              │ │ • Migrations │ │              │
│ • Users      │ │ • Relations  │ │ • Logos      │
│ • Jobs       │ │ • Queries    │ │ • Banners    │
│ • Reports    │ │              │ │ • Resumes    │
└──────────────┘ └──────────────┘ └──────────────┘
```

### 6.2 Request Flow Diagram

```
Client Request
     │
     ▼
┌─────────────────┐
│  Gin Router     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ CORS Middleware │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     No auth token
│  RequireAuth    │────────────────────► 401 Unauthorized
└────────┬────────┘
         │ Valid JWT
         ▼
┌─────────────────┐     Wrong role
│   CheckRole     │────────────────────► 403 Forbidden
└────────┬────────┘
         │ Authorized
         ▼
┌─────────────────┐     User banned
│ CheckPunishment │────────────────────► 403 Forbidden
└────────┬────────┘
         │ Not punished
         ▼
┌─────────────────┐
│   Controller    │
│   (Handler)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Database/      │
│  Storage Access │
└────────┬────────┘
         │
         ▼
   JSON Response
```

---

## 7. Module Structure

### 7.1 Package Organization

```
internal/
├── auth/                    # Authentication & Authorization
│   ├── jwt.go              # JWT token generation/validation
│   ├── local_login.go      # Username/password authentication
│   ├── oauth_login.go      # Google OAuth handler
│   └── oauth.go            # OAuth utilities
│
├── controller/              # HTTP request handlers (decomposed)
│   ├── admin/              # Admin operations
│   │   ├── controller.go
│   │   └── admin_test.go
│   ├── application/        # Job applications
│   ├── company/            # Company profile management
│   ├── cpsk/               # CPSK profile management
│   ├── file/               # File upload/download
│   │   ├── cloud_storage.go
│   │   └── controller.go
│   ├── jobpost/            # Job posting CRUD
│   │   ├── controller.go
│   │   └── jobpost_test.go
│   ├── punishment/         # User bans/suspensions
│   ├── report/             # User/post reporting
│   └── verification/       # Company verification (AI & manual)
│
├── database/                # Database connection & ORM
│   ├── database.go         # Connection management
│   └── testDB.go           # Test database setup
│
├── middleware/              # Request processing pipeline
│   ├── check_punishment.go # Verify user not banned/suspended
│   ├── check_role.go       # RBAC enforcement
│   ├── require_auth.go     # JWT authentication
│   └── size_limit.go       # File upload size validation
│
├── model/                   # Data models & business entities
│   ├── application.go      # Job application model
│   ├── file.go             # File metadata model
│   ├── jobpost-model.go    # Job post model
│   ├── oauth_response.go   # OAuth response structures
│   ├── report.go           # Reporting models
│   ├── user.go             # User models (all types)
│   └── util.go             # Model utilities
│
├── server/                  # HTTP server setup
│   ├── routes.go           # Route registration
│   ├── routes_test.go      # Route tests
│   └── server.go           # Server initialization
│
├── testutil/                # Shared testing utilities
│   └── http_helper.go      # HTTP request helpers for tests
│
└── utilities/               # Shared utilities
    ├── contains.go         # Array contains helper
    ├── password.go         # Password hashing
    ├── test_helper.go      # Test utilities
    └── util.go             # General utilities
```

### 7.2 Package Responsibilities

| Package | Responsibility | Key Components |
|---------|---------------|----------------|
| `auth` | User authentication & JWT management | OAuth handlers, Local auth, JWT utils |
| `controller/*` | Business logic & HTTP handling | Domain-specific controllers |
| `database` | Database connection & ORM setup | GORM configuration, migrations |
| `middleware` | Request processing & validation | Auth, RBAC, punishment checks |
| `model` | Data structures & relationships | User types, JobPost, Report, etc. |
| `server` | HTTP server & routing | Gin setup, route registration |
| `testutil` | Testing infrastructure | Test helpers, mocks |
| `utilities` | Cross-cutting utilities | Password hashing, validators |

---

## 8. Data Architecture

### 8.1 Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────┐
│                        User (Base)                      │
│  • ID (UUID, PK)                                        │
│  • Email (unique)                                       │
│  • Username (unique)                                    │
│  • Role (admin/company/cpsk/visitor)                    │
│  • PunishmentID (FK, nullable)                          │
└────────────┬────────────────────────────────────────────┘
             │
             │ Inherited by
     ┌───────┴────────┬─────────────┬──────────────┐
     │                │             │              │
┌────▼─────┐  ┌──────▼──────┐ ┌────▼────┐  ┌──────▼──────┐
│  Admin   │  │  Company    │ │  CPSK   │  │  Visitor    │
│  User    │  │    User     │ │  User   │  │    User     │
└──────────┘  │             │ │         │  └─────────────┘
              │ • LogoID    │ │• ResumeID│
              │ • BannerID  │ └─────┬────┘
              │ • Verified  │       │
              └──────┬──────┘       │
                     │              │
                     │ 1:N          │ N:M
                     │              │
              ┌──────▼──────┐       │
              │  Job Post   │       │
              │             │◄──────┘
              │ • Title     │  Applications
              │ • Location  │
              │ • Salary    │
              └──────┬──────┘
                     │
                     │ 1:N
                     │
              ┌──────▼──────┐
              │ Application │
              │             │
              │ • PostID    │
              │ • CPSK_ID   │
              │ • Status    │
              └─────────────┘

┌─────────────────┐         ┌─────────────────┐
│  ReportOnUser   │         │  ReportOnPost   │
│                 │         │                 │
│ • ReporterID    │         │ • ReporterID    │
│ • ReportedID    │         │ • ReportedID    │
│ • Status        │         │ • Status        │
└─────────────────┘         └─────────────────┘

┌─────────────────┐         ┌─────────────────┐
│  Punishment     │         │      File       │
│                 │         │                 │
│ • Type (ban/    │         │ • StorageKey    │
│   suspend)      │         │ • ContentType   │
│ • EndTime       │         │ • Size          │
└─────────────────┘         └─────────────────┘
```

### 8.2 Key Data Models

#### **User Hierarchy**
```go
// Base user model
type User struct {
    ID           uuid.UUID `gorm:"primaryKey;type:uuid"`
    Username     string    `gorm:"unique;not null"`
    Email        string    `gorm:"unique;not null"`
    Password     string
    Role         string    `gorm:"not null"`
    PunishmentID *uint
    Punishment   *PunishmentStruct
}

// Specialized user types
type CompanyUser struct {
    UserID         uuid.UUID
    User           User
    Name           string
    Industry       string
    VerifiedStatus string  // Pending/Verified/Unverified
    LogoID         *int
    BannerID       *int
    JobPost        []JobPost
}

type CPSKUser struct {
    UserID   uuid.UUID
    User     User
    FirstName string
    LastName  string
    ResumeID  *int
}
```

#### **Job Post Model**
```go
type JobPost struct {
    ID            uint
    CompanyUserID uuid.UUID
    CompanyUser   CompanyUser
    Title         string
    Desc          string
    Location      string
    Salary        string
    Tags          []string
    PostTime      time.Time
    Expiring      *time.Time
    Applications  []Application
}
```

#### **Report Models**
```go
type ReportCommon struct {
    Reporter     uuid.UUID
    ReporterUser User
    Reason       string
    Status       string  // pending/resolved/rejected
    AdminNote    string
}

type ReportOnUser struct {
    ID             uint
    ReportedUserID uuid.UUID
    ReportedUser   User
    ReportCommon
}

type ReportOnPost struct {
    ID             uint
    ReportedPostID uint
    ReportedPost   JobPost
    ReportCommon
}
```

### 8.3 Database Schema Design Principles

1. **UUID Primary Keys**: All users use UUID for distributed system compatibility
2. **Foreign Key Constraints**: Cascade deletes ensure referential integrity
3. **Indexes**: Applied on frequently queried fields (email, username, role)
4. **Nullable Fields**: Optional relationships (e.g., Punishment, Logo) are nullable
5. **Enums via Constraints**: Role, status fields validated via CHECK constraints
6. **Embedded Structs**: Shared fields use composition (ReportCommon, EditableInfo)

---

## 9. Security Architecture

### 9.1 Authentication Mechanisms

#### **OAuth 2.0 (Google)**
```go
googleOauth := &oauth2.Config{
    ClientID:     os.Getenv("CPSK_GOOGLE_AUTH_CLIENT"),
    ClientSecret: os.Getenv("CPSK_GOOGLE_AUTH_SECRET"),
    Scopes:       []string{"email", "profile", "openid"},
    Endpoint:     google.Endpoint,
}
```

**Flow:**
1. Client redirects to Google OAuth
2. User authorizes application
3. Callback receives authorization code
4. Exchange code for user info
5. Create/update user in database
6. Issue JWT token

#### **Local Authentication**
```go
// Password hashing with bcrypt
hashedPassword, _ := bcrypt.GenerateFromPassword([]byte(password), 10)

// Password verification
err := bcrypt.CompareHashAndPassword([]byte(hashedPassword), []byte(password))
```

**Flow:**
1. User submits username/password
2. Lookup user in database
3. Compare hashed passwords
4. Issue JWT token on success

#### **JWT Token Management**
```go
token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
    "sub": userID,
    "iss": "HireMeMaybe",
    "exp": time.Now().Add(time.Hour * 24 * 7).Unix(),
})
```

**Token Contents:**
- `sub`: User ID (UUID)
- `iss`: Issuer (application name)
- `exp`: Expiration timestamp (7 days)

### 9.2 Authorization Model (RBAC)

#### **Role Definitions**
```go
const (
    RoleAdmin   = "admin"
    RoleCompany = "company"
    RoleCPSK    = "cpsk"
    RoleVisitor = "visitor"
)
```

#### **Role Permissions Matrix**

| Resource | Admin | Company | CPSK | Visitor |
|----------|-------|---------|------|---------|
| View Job Posts | ✅ | ✅ | ✅ | ✅ |
| Create Job Post | ✅ | ✅ | ❌ | ❌ |
| Edit Own Job Post | ✅ | ✅ | ❌ | ❌ |
| Delete Job Post | ✅ | ✅ (own) | ❌ | ❌ |
| Apply to Job | ❌ | ❌ | ✅ | ❌ |
| View Company Profile | ✅ | ✅ | ✅ | ✅ |
| Edit Company Profile | ✅ | ✅ (own) | ❌ | ❌ |
| Create Report | ✅ | ✅ | ✅ | ✅ |
| Manage Reports | ✅ | ❌ | ❌ | ❌ |
| Verify Companies | ✅ | ❌ | ❌ | ❌ |
| Punish Users | ✅ | ❌ | ❌ | ❌ |

#### **Middleware Enforcement**
```go
// Require specific role(s)
needAdmin := needAuth.Group("")
needAdmin.Use(middleware.CheckRole(model.RoleAdmin))

// Multiple roles allowed
reportRoute.POST("/post", middleware.CheckRole(model.RoleCPSK, model.RoleVisitor), ...)
```

### 9.3 Punishment System

```go
type PunishmentStruct struct {
    PunishmentType string      // "ban" or "suspend"
    PunishStart    time.Time
    PunishEnd      *time.Time  // nil = permanent
    Reason         string
}

// Middleware checks punishment status
func CheckPunishment(db *database.DBinstanceStruct, punishmentType string) gin.HandlerFunc {
    // Block banned users from all endpoints
    // Block suspended users from specific actions
}
```

**Punishment Types:**
- **Ban**: Blocks all authenticated endpoints
- **Suspend**: Blocks specific actions (posting jobs, applying)

### 9.4 Input Validation

```go
// Request body validation with struct tags
type CreateJobPostRequest struct {
    Title    string   `json:"title" binding:"required,min=1,max=200"`
    Location string   `json:"location" binding:"required"`
    Salary   string   `json:"salary" binding:"required"`
    Tags     []string `json:"tags" binding:"required,min=1"`
}

// Gin automatic validation
if err := c.ShouldBindJSON(&req); err != nil {
    c.JSON(http.StatusBadRequest, utilities.ErrorResponse{Error: "Invalid input"})
    return
}
```

### 9.5 Security Best PracticesApplied

1. **SQL Injection Prevention**: GORM parameterized queries
2. **Password Security**: Bcrypt hashing with salt
3. **Token Security**: Short-lived JWT tokens (7 days)
4. **CORS Configuration**: Whitelist allowed origins
5. **File Upload Security**: Size limits, content-type validation
6. **Error Messages**: Generic errors to avoid information leakage
7. **HTTPS Enforcement**: In production deployment

---

## 10. API Design

### 10.1 RESTful Principles

**Resource-Based URLs:**
```
GET    /api/v1/jobpost           # List job posts
POST   /api/v1/jobpost           # Create job post
GET    /api/v1/jobpost/:id       # Get specific job post
PATCH  /api/v1/jobpost/:id       # Update job post
DELETE /api/v1/jobpost/:id       # Delete job post
```

**HTTP Methods:**
- `GET`: Retrieve resources
- `POST`: Create resources
- `PATCH`: Partial update
- `PUT`: Full update
- `DELETE`: Remove resources

**Status Codes:**
- `200 OK`: Success
- `201 Created`: Resource created
- `400 Bad Request`: Invalid input
- `401 Unauthorized`: Missing/invalid auth
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server error

### 10.2 API Versioning

```go
v1 := r.Group("/api/v1")
// All routes under /api/v1/...
```

**Benefits:**
- Allows backward-compatible changes
- Future versions can coexist
- Clear API evolution path

### 10.3 Authentication Header

```
Authorization: Bearer <JWT_TOKEN>
```

### 10.4 Swagger Documentation

Following swaggo format

```go
// Swagger annotations in code
// @Summary Create a new job post
// @Description Creates a new job posting for the authenticated company
// @Tags Jobpost
// @Accept json
// @Produce json
// @Param Authorization header string true "Bearer token"
// @Param jobpost body CreateJobPostRequest true "Job post details"
// @Success 201 {object} JobPost
// @Failure 400 {object} ErrorResponse
// @Router /jobpost [post]
```

**Access:** `GET /swagger/index.html`

---

## 11. Technology Stack

### 11.1 Core Technologies

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Language | Go | 1.24.6 | Backend implementation |
| Web Framework | Gin | 1.10.1 | HTTP routing & middleware |
| ORM | GORM | 1.30.1 | Database abstraction |
| Database | PostgreSQL | Latest | Data persistence |
| Authentication | JWT | v4.5.2 | Token-based auth |
| OAuth | golang.org/x/oauth2 | 0.30.0 | Google OAuth |
| Password | bcrypt (crypto) | 0.42.0 | Password hashing |
| Cloud Storage | Google Cloud Storage | 1.57.1 | File storage |

### 11.2 Development Tools

| Tool | Purpose |
|------|---------|
| Docker | Database containerization |
| Make | Build automation |
| Swagger | API documentation |
| golangci-lint | Code linting |
| testcontainers | Integration testing |
| testify | Test assertions |

### 11.3 Key Dependencies

```go
// Web & HTTP
github.com/gin-gonic/gin
github.com/gin-contrib/cors

// Database
gorm.io/gorm
gorm.io/driver/postgres
github.com/jackc/pgx/v5
github.com/google/uuid
github.com/lib/pq

// Authentication
github.com/golang-jwt/jwt/v4
golang.org/x/oauth2
golang.org/x/crypto

// Cloud Services
cloud.google.com/go/storage

// Testing
github.com/testcontainers/testcontainers-go
github.com/stretchr/testify

// Documentation
github.com/swaggo/gin-swagger
github.com/swaggo/files
github.com/swaggo/swag

// Configuration
github.com/joho/godotenv
```

---

## 12. Key Design Decisions

### 12.1 Controller Decomposition

**Decision:** Split monolithic `JobController` into domain-specific controllers

**Context:** Original design had all handlers in one `JobController` struct, leading to:
- 500+ lines of code in single file
- Unclear responsibilities
- Difficult to navigate and maintain

**Solution:**
```
Before:
internal/controller/
  └── controller.go (all handlers)

After:
internal/controller/
  ├── admin/
  ├── application/
  ├── company/
  ├── cpsk/
  ├── file/
  ├── jobpost/
  ├── punishment/
  ├── report/
  └── verification/
```

**Rationale:**
- Single Responsibility Principle
- Better code organization
- Easier to test and maintain
- Clear domain boundaries

**Trade-offs:**
- More packages to manage
- Slightly more imports
- ✅ Better long-term maintainability

### 12.2 Middleware-Based Authorization

**Decision:** Use middleware chain for authentication and authorization

**Alternative Considered:** Check auth in each handler function

**Chosen Approach:**
```go
needAuth := v1.Group("")
needAuth.Use(
    middleware.RequireAuth(s.DB),
    middleware.CheckPunishment(s.DB, model.BanPunishment)
)

needAdmin := needAuth.Group("")
needAdmin.Use(middleware.CheckRole(model.RoleAdmin))
```

**Rationale:**
- DRY principle - no repeated auth code
- Declarative security - clear at route level
- Easy to test middleware independently
- Consistent enforcement across all routes

**Trade-offs:**
- Additional middleware overhead (minimal)
- ✅ Much cleaner than per-handler checks

### 12.3 Cloud Storage for Files

**Decision:** Use Google Cloud Storage instead of local filesystem

**Alternatives Considered:**
1. Local filesystem storage
2. Database BLOB storage
3. Cloud storage (chosen)

**Rationale:**
- **Scalability**: No local disk limits
- **Reliability**: Cloud provider SLAs
- **Performance**: CDN capabilities
- **Separation**: Decouple storage from app servers
- **Cost**: Pay per usage

**Trade-offs:**
- External dependency
- Network latency for uploads/downloads
- Potential cost implications
- ✅ Worth it for production scalability

### 12.4 UUID for User IDs

**Decision:** Use UUID instead of auto-increment integers

**Rationale:**
- **Distributed Systems**: Can generate IDs without coordination
- **Security**: Non-sequential, harder to enumerate
- **Merging**: Can merge databases without ID conflicts
- **Privacy**: Less information leakage

**Trade-offs:**
- Larger storage (16 bytes vs 4/8 bytes)
- Slightly slower joins
- ✅ Better for modern distributed architectures

### 12.5 Embedded Structs for Shared Fields

**Decision:** Use composition with embedded structs

**Example:**
```go
type ReportCommon struct {
    Reporter  uuid.UUID
    Reason    string
    Status    string
}

type ReportOnUser struct {
    ID             uint
    ReportedUserID uuid.UUID
    ReportCommon   // Embedded
}
```

**Rationale:**
- DRY principle
- Easy to maintain shared fields
- Go idiom (composition over inheritance)
- GORM supports embedded structs

### 12.6 Separate Test Utilities Package

**Decision:** Create `testutil` package for shared test helpers

**Context:** Test helper functions were duplicated across test files

**Solution:**
```go
// internal/testutil/http_helper.go
func MakeJSONRequest(...) (*httptest.ResponseRecorder, map[string]interface{}) {
    // Reusable test helper
}
```

**Rationale:**
- DRY for test code
- Accessible from all test files
- Consistent test setup

### 12.7 Panic on Startup Failures

**Decision:** Use `panic()` for critical initialization failures

**Example:**
```go
cloudStorageClient, err := file.NewCloudStorageClient(...)
if err != nil {
    panic("Failed to create cloud storage client: " + err.Error())
}
```

**Rationale:**
- Fail fast at startup
- Critical services must be available
- Better than running with broken functionality
- Clear error message in logs

**When NOT to panic:** During request handling - return proper errors

---

## 13. Cross-Cutting Concerns

### 13.1 Logging

```go
// Gin provides default logging middleware
r := gin.Default()  // Includes Logger and Recovery

// Logs include:
// - HTTP method and path
// - Status code
// - Response time
// - Client IP
```

**Log Format:**
```
[GIN] 2025/11/05 - 10:00:00 | 200 |     2.5ms | 127.0.0.1 | GET  /api/v1/jobpost
```

### 13.2 Error Handling

**Consistent Error Response:**
```go
type ErrorResponse struct {
    Error string `json:"error"`
}

// Usage
c.JSON(http.StatusBadRequest, utilities.ErrorResponse{
    Error: "Invalid request body",
})
```

**Error Handling Strategy:**
1. Validate input early
2. Return specific HTTP status codes
3. Log internal errors
4. Return generic messages to clients (avoid info leakage)

### 13.3 Configuration Management

**Environment Variables:**
```bash
# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=secret
DB_NAME=hirememaybe

# OAuth
CPSK_GOOGLE_AUTH_CLIENT=xxx
CPSK_GOOGLE_AUTH_SECRET=yyy

# Cloud Storage
CLOUD_STORAGE_BUCKET=my-bucket

# Security
JWT_SECRET=secret-key
ALLOW_ORIGIN=http://localhost:3000
```

**Loading:**
```go
import _ "github.com/joho/godotenv/autoload"

// Environment variables automatically loaded from .env
bucketName := os.Getenv("CLOUD_STORAGE_BUCKET")
```

### 13.4 Database Migrations

```go
func (db *DBinstanceStruct) Migrate() error {
    return db.DB.AutoMigrate(
        &model.User{},
        &model.CompanyUser{},
        &model.CPSKUser{},
        &model.JobPost{},
        &model.Application{},
        &model.ReportOnUser{},
        &model.ReportOnPost{},
        &model.PunishmentStruct{},
        &model.File{},
    )
}
```

**GORM AutoMigrate:**
- Creates tables if not exist
- Adds missing columns
- Creates indexes
- Sets up foreign keys
- ⚠️ Does NOT delete columns (safe for production)

### 13.5 Testing Strategy

**Test Types:**
1. **Unit Tests**: Individual functions and methods

**Test Infrastructure:**
```go
// Testcontainers for real PostgreSQL
func GetTestDB() (func(), *DBinstanceStruct, error) {
    // Spins up PostgreSQL container
    // Returns teardown function
}

// Shared test helpers
func MakeJSONRequest(...) // HTTP request helper
func GetAccessToken(...)  // Auth token for tests
```

**Running Tests:**
```bash
make test        # Unit tests
```

### 13.6 CORS Configuration

```go
r.Use(cors.New(cors.Config{
    AllowOrigins:     []string{"http://localhost:3000"},
    AllowMethods:     []string{"GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH"},
    AllowHeaders:     []string{"Accept", "Authorization", "Content-Type"},
    AllowCredentials: true,
}))
```

## 14. Future Improvements & Recommendations

### 14.1 Architecture Improvements

#### **2. Add Service Layer**
**Current State:** Business logic mixed in controllers

**Example:**
```go
type JobPostService interface {
    CreateJobPost(req CreateJobPostRequest, companyID uuid.UUID) (*model.JobPost, error)
    GetActiveJobPosts(filters JobPostFilter) ([]model.JobPost, error)
}

// Business rules in service
func (s *JobPostService) CreateJobPost(...) (*model.JobPost, error) {
    // Validate company is verified
    // Check posting limits
    // Apply business rules
    return s.repo.Create(post)
}
```

**Benefits:**
- Clear separation of concerns
- Reusable business logic
- Easier to test business rules
- Supports multiple interfaces (HTTP, CLI, gRPC)

---

### 14.2 Testing Improvements

#### **9. Increase Test Coverage**
**Current State:** Limited test coverage

**Recommended:**
- Unit tests for all services
- Integration tests for repositories
- E2E tests for critical flows
- Contract tests for APIs

**Target:**
- 80%+ code coverage
- All business logic tested
- Critical paths fully covered

---

### 14.3 Performance Improvements

#### **13. Implement Rate Limiting**
**Current State:** No rate limiting

**Recommended:**
```go
import "github.com/ulule/limiter/v3"

// Rate limiting middleware
func RateLimitMiddleware() gin.HandlerFunc {
    // Limit by IP or user ID
    // Different limits per endpoint
}
```

**Benefits:**
- Prevent abuse
- Protect resources
- Fair usage

---

### 14.4 Observability Improvements

#### **14. Add Structured Logging**
**Current State:** Basic Gin logging

**Benefits:**
- Machine-readable logs
- Better log analysis
- Easier debugging

---

#### **15. Add Metrics & Monitoring**
**Current State:** No metrics collection

**Metrics to track:**
- Request rate
- Response time
- Error rate
- Database query time
- Active users

---

### 14.5 Security Enhancements

#### **17. Add Input Sanitization**
**Current State:** Basic validation only

**Recommended:**
- XSS prevention
- SQL injection prevention (already handled by GORM)
- NoSQL injection prevention
- File upload validation enhancement

```go
import "github.com/microcosm-cc/bluemonday"

// Sanitize HTML input
p := bluemonday.UGCPolicy()
sanitized := p.Sanitize(userInput)
```

---

#### **19. Add Security Headers**
**Current State:** Basic CORS only

**Recommended:**
```go
import "github.com/gin-contrib/secure"

r.Use(secure.New(secure.Config{
    STSSeconds:           31536000,
    FrameDeny:            true,
    ContentTypeNosniff:   true,
    BrowserXssFilter:     true,
    ContentSecurityPolicy: "default-src 'self'",
}))
```

---

### 14.6 Scalability Improvements

#### **25. Implement Async Job Processing**
**Current State:** Synchronous processing

**Recommended:**
```go
// Use job queue for:
// - Email notifications
// - Report generation
// - AI verification
// - Image processing

// Technologies:
// - Redis + Bull
// - RabbitMQ
// - AWS SQS
```

---

#### **26. Add Database Read Replicas**
**Current State:** Single database instance

**Recommended:**
- Read replicas for queries
- Write to primary only
- Load balancing across replicas

---

### 14.7 Code Organization

#### **27. Implement Feature-Based Structure**
**Current State:** Layer-based structure (controller/, model/, etc.)

**Alternative:** Feature-based organization
```
internal/
  ├── jobpost/
  │   ├── controller.go
  │   ├── service.go
  │   ├── repository.go
  │   ├── model.go
  │   └── jobpost_test.go
  ├── company/
  └── user/
```

**Benefits:**
- Related code together
- Easier to navigate
- Clear feature boundaries

---

## Appendices

### A. Glossary

| Term | Definition |
|------|------------|
| **CPSK** | Computer Engineering and Software and Knowledge Engineering students |
| **JWT** | JSON Web Token - authentication token format |
| **OAuth** | Open Authorization protocol for third-party authentication |
| **GORM** | Go Object-Relational Mapping library |
| **RBAC** | Role-Based Access Control |
| **Middleware** | Functions that process requests before reaching handlers |
| **Controller** | Component handling HTTP requests and business logic |

---

