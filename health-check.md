# Application Health Check

## Endpoint
`GET /health`

## Expected response
HTTP status: `200 OK`

```json
{
  "status": "ok"
}
```

A health-check endpoint lets monitoring systems verify that an application is responding.

## Monitoring Integration
Monitoring tools can periodically call this endpoint to verify application availability and detect service failures.
