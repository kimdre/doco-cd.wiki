## Available endpoints

### Webhook listener

The application listens for incoming webhooks on the `/v1/webhook` endpoint, with the port specified by the `HTTP_PORT` environment variable, see [App Settings](App-Settings#available-settings).
The webhook payload is expected to be in JSON format and must contain the payload from a supported the Git provider, see [Supported Git Providers](Home#supported-git-providers).

### Health Check

The application exposes a health check endpoint at `/v1/health` that, if the application is healthy, returns a 200 status code and the following JSON response:

```json
{
  "details": "healthy"
}
```

If the application is not healthy, the endpoint returns a 503 status code and the following JSON response:

```json
{
  "details": "unhealthy",
  "error": "some error message"
}
```