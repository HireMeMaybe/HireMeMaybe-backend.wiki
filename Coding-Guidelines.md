# Golang

## 1. Naming Conventions
- **Packages**: Short, use lowercase, no underscores or mixed caps.  
✅ `jsonutil` ❌ `JsonUtil`
- **Variables and Functions**: use `camelCase`.  
✅ `userCount` ❌ `User_count`
- **Exported names**: use `PascalCase`.  
✅ `ParseRequest` ❌ `parse_request`
- **Constants**: use `PascalCase` for exported and `camelCase` for unexported.  
✅ `MaxUsers`, `defaultTimeout`
- Avoid abbreviations unless they are widely accepted (`URL`, `ID`, `HTTP`).

## 2. Code Formatting
- Always use `go fmt ./...` before committing code.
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

## 3. Lintings
* Always use `golangci-lint` before commit

## 4. General Best Practices
* Keep functions small and focused (ideally < 50 lines).
* Avoid global variables.
* Prefer composition over inheritance.
* Fail fast and handle errors close to where they occur.
* Consistency is more important than perfection.
