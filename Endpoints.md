# Webhook Listener

The application listens for incoming webhooks on the `/v1/webhook` endpoint with the port specified by the `HTTP_PORT` environment variable, see [App Settings](App-Settings#available-settings).
The webhook payload is expected to be in JSON format and must contain the payload from a supported the Git provider, see [Supported Git Providers](Home#supported-git-providers).

## With custom Target

You can specify multiple deployment target configurations in a mono-repo style setup using the application's dynamic webhook path.
This allows you to deploy to different targets/locations from a single repository.

If a webhook payload gets sent to a custom path suffix `/v1/webhook/<custom_name>`, the application will look for
a deployment configuration file with the same pattern in its name `.doco-cd.<custom_name>.yaml`.

### Examples

| Webhook Target              | Deployment Config File        |
|-----------------------------|-------------------------------|
| `/v1/webhook/gitea`         | `.doco-cd.gitea.yaml`         |
| `/v1/webhook/paperless-ngx` | `.doco-cd.paperless-ngx.yaml` |
| `/v1/webhook/my.server.com` | `.doco-cd.my.server.com.yaml` |

# Health Check

The application exposes a health check endpoint at `/v1/health` that, if the application is healthy, returns a `200` status code and the following JSON response:

```json
{
  "details": "healthy"
}
```

If the application is not healthy, the endpoint returns a `503` status code and the following JSON response:

```json
{
  "details": "unhealthy",
  "error": "some error message"
}
```

# Prometheus Metrics

The application exposes Prometheus metrics at the `/metrics` endpoint. This endpoint provides various metrics about the application's performance and health, which can be scraped by a Prometheus server for monitoring purposes.

By default, this endpoint is available on Port `9120`, but can be configured using the `METRICS_PORT` environment variable, see [App Settings](App-Settings#available-settings).
