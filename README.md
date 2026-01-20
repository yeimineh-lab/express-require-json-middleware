# requireJson Middleware (Express)

## Need / Problem
In REST APIs, many endpoints expect JSON. If a client sends the wrong Content-Type or sends an empty/invalid JSON body, the server can behave inconsistently and each route ends up duplicating validation logic.

## Solution
A reusable Express middleware that enforces JSON requests for routes that require a body.

## What it does
- Applies to POST, PUT, PATCH
- Requires `Content-Type: application/json`
- Optionally requires a non-empty JSON body
- Returns clear error responses (415 or 400)

## Example usage
```js
const express = require("express");
const { requireJson } = require("./src/requireJson");

const app = express();
app.use(express.json());

app.post("/api/example", requireJson(), (req, res) => {
  res.json({ ok: true, body: req.body });
});
Expected behavior
200 OK when valid JSON is sent

415 Unsupported Media Type when Content-Type is not application/json

400 Bad Request when body is missing/empty (if enabled)



## Middleware: requireJson

### Problem
APIs that expect JSON often fail when clients send incorrect or missing
Content-Type headers. This leads to unclear errors and duplicated validation
logic in routes.

### Solution
This middleware ensures that incoming requests declare
`Content-Type: application/json` before reaching the route handler.

If the requirement is not met, the request is rejected early with HTTP 415.
