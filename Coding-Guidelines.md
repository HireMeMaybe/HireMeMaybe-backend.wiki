# Golang

## 1. Project structure
- This project use boilerplate from [go-blueprint](https://github.com/Melkeydev/go-blueprint)
```
root
root
├── Makefile
├── README.md
├── cmd
│   └── api
│       └── main.go
├── docker-compose.yml
├── go.mod
├── go.sum
├── internal
    ├── auth
    ├── database
    │   ├── database.go
    ├── model
    └── server
       ├── routes.go
       └── server.go

```
- Most part of code will develop inside `/internal` which will contains several module
- `internal/auth` will contains logic about authentication such as Oauth2, Login/Logout
- `internal/database` will contain connection interface for database
- `internal/model` will contain model for ORM 
- `internal/server` will contain implementation of server and it's handler
- `cmd/api/main.go` will contain only starting script. Implementation and logic should not belong there

## 2. Naming Conventions
- **Packages**: Short, use lowercase, no underscores or mixed caps.  
✅ `jsonutil` ❌ `JsonUtil`
- **Variables and Functions**: use `camelCase`.  
✅ `userCount` ❌ `User_count`
- **Exported names**: use `PascalCase`.  
✅ `ParseRequest` ❌ `parse_request`
- **Constants**: use `PascalCase` for exported and `camelCase` for unexported.  
✅ `MaxUsers`, `defaultTimeout`
- Avoid abbreviations unless they are widely accepted (`URL`, `ID`, `HTTP`).

## 3. Code Formatting
- Always use `go fmt ./...` before committing code.
- Or use `golangci-lint fat`
- Limit lines to **80–100 characters** when possible.
- Use **tabs** (not spaces) for indentation (Go default).
- Group imports:
```go
import (
    "fmt"
    "net/http"

    "github.com/pkg/errors"

    "myproject/internal/auth"
)
```

## 4. Lintings
* Always use `golangci-lint lint` before commit

## 5. General Best Practices
* Keep functions small and focused (ideally < 50 lines).
* Avoid global variables.
* Prefer composition over inheritance.
* Fail fast and handle errors close to where they occur.
* Consistency is more important than perfection.
