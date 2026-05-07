---
name: testcurl
description: Generate test curl commands for an endpoint or any function that makes HTTP requests. Use when the user wants to test an API endpoint, simulate an outgoing request, needs a curl example, or says "generate curl for".
user-invocable: true
argument-hint: "<endpoint path, handler name, or function name>"
---

Generate a ready-to-run curl command for testing an endpoint or reproducing an outgoing HTTP request made by a function in this project.

## Steps

1. Identify the target from `$ARGUMENTS`:
   - **If it's a route/endpoint**: find the route definition file (e.g., routes.go, router files, route configs) to locate the matching route and handler.
   - **If it's a function name**: find the function in the codebase and read it to understand what HTTP request it makes (URL, method, headers, body).

2. Read the relevant code to understand:
   - HTTP method (GET, POST, DELETE, etc.)
   - Target URL (for outgoing requests: the external service URL the function calls)
   - Request body shape (JSON fields, required vs optional)
   - Required headers (auth tokens, API keys, content type, custom headers)
   - Query parameters if any
   - What the response looks like

3. If the code marshals/unmarshals a struct, read the struct definition to get accurate field names and types.

4. Build a curl command with:
   - For **inbound endpoints**: `localhost:8080` as the default base URL
   - For **outgoing requests**: the actual external URL the function calls (with placeholders for dynamic segments like IDs)
   - Correct HTTP method via `-X`
   - `-H "Content-Type: application/json"` for POST/PUT requests
   - `-H "Authorization: Bearer <token>"` placeholder if auth is needed
   - Any other required headers the code sets
   - A `-d '{...}'` body with realistic example data based on the struct fields and any test data found in the codebase
   - Use `jq` pipe at the end for readability: `| jq .`

5. If the function/endpoint has multiple usage patterns (e.g., create vs update, different event types), show a curl for each.

## Output

Print only the curl command(s) — no explanations or preamble. Add a brief inline comment above each command if showing multiple variants.
