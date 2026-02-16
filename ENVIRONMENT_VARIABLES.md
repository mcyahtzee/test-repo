# Environment Variables Guide

Environment variables are key-value pairs set outside your application that configure its behavior at runtime. They keep secrets out of source code, enable different configurations per environment (dev, staging, production), and follow the [Twelve-Factor App](https://12factor.net/config) methodology.

## Setting Environment Variables

### In the Shell

```bash
# Set for the current session
export DATABASE_URL="postgres://localhost:5432/mydb"

# Set for a single command
DATABASE_URL="postgres://localhost:5432/mydb" node server.js
```

### Using a `.env` File

Store variables in a `.env` file at the project root:

```
DATABASE_URL=postgres://localhost:5432/mydb
API_KEY=your-api-key-here
NODE_ENV=development
PORT=3000
```

**Never commit `.env` files to version control.** Add `.env` to your `.gitignore`.

Provide a `.env.example` with placeholder values so other developers know which variables are required:

```
DATABASE_URL=postgres://user:password@host:port/dbname
API_KEY=your-api-key
NODE_ENV=development
PORT=3000
```

## Accessing Environment Variables

### Node.js

```js
// Built-in
const dbUrl = process.env.DATABASE_URL;

// With dotenv (npm install dotenv)
require('dotenv').config();
const apiKey = process.env.API_KEY;
```

### Python

```python
import os

db_url = os.environ.get("DATABASE_URL")

# With python-dotenv (pip install python-dotenv)
from dotenv import load_dotenv
load_dotenv()
api_key = os.environ.get("API_KEY")
```

### Go

```go
import "os"

dbURL := os.Getenv("DATABASE_URL")
```

### Bash / Shell Scripts

```bash
echo "$DATABASE_URL"

# With a default fallback
echo "${PORT:-3000}"
```

## Best Practices

1. **Never commit secrets.** Keep API keys, passwords, and tokens in environment variables, not in code.
2. **Provide a `.env.example`.** Document every required variable with placeholder values.
3. **Validate on startup.** Fail fast if a required variable is missing rather than encountering errors later at runtime.
4. **Use descriptive names.** Prefix with the service or app name to avoid collisions (e.g., `MYAPP_DATABASE_URL`).
5. **Don't use environment variables for complex data.** They are strings. Use config files for structured data.
6. **Keep per-environment files separate.** Use `.env.development`, `.env.production`, etc., if your framework supports it.

## Validation Example (Node.js)

```js
const required = ['DATABASE_URL', 'API_KEY', 'SESSION_SECRET'];

for (const name of required) {
  if (!process.env[name]) {
    console.error(`Missing required environment variable: ${name}`);
    process.exit(1);
  }
}
```

## CI/CD and Production

- **CI systems** (GitHub Actions, GitLab CI, etc.) let you set environment variables or secrets in their UI or config files.
- **Docker** supports `--env-file .env` or `-e VAR=value` flags.
- **Cloud platforms** (AWS, GCP, Heroku, etc.) provide dashboards or CLI tools for managing environment variables.

Store production secrets in a dedicated secrets manager (AWS Secrets Manager, HashiCorp Vault, etc.) rather than plain `.env` files on servers.
