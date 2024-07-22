## Available Settings

The application can be configured using the following environment variables:

To configure a deployment, see the [deployment settings](https://github.com/kimdre/docker-compose-webhook/wiki/Deploy-Settings).

> [!NOTE]
> Settings without a default value are required.

| Key                           | Type   | Description                                                                                                                       | Default value             |
|-------------------------------|--------|-----------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| `GIT_ACCESS_TOKEN`            | string | Access token with `repo` scope (required for private repositories)                                                                |                           |
| `WEBHOOK_SECRET`              | string | Secret for authentication to the webhook                                                                                          |                           |
| `DEPLOYMENT_CONFIG_FILE_NAME` | string | Path to the deployment configuration file in a repository. <br/>[Go regex syntax](https://pkg.go.dev/regexp/syntax) is supported. | `.compose-deploy.y(a)?ml` |
| `LOG_LEVEL`                   | string | Log level of the app. <br/>Possible values: `debug`, `info`, `warning`, `error`                                                   | `INFO`                    |
| `HTTP_PORT`                   | number | Port on which the application will listen for incoming webhooks                                                                   | `80`                      |


## Specifying the settings

You can set the settings directly in the `docker-compose.yml` file with the `environment` option
or in a separate `.env` file with the `env_file` option.

Both options can be used at the same time.

### With `env_file`

Example with `env_file` option:
```yaml
services:
  app:
    env_file:
      - .env
```

The settings in the `.env` file should be in the format `KEY=VALUE` or `KEY: VALUE` and separated by a newline.

Example `.env` file:
```yaml
GIT_ACCESS_TOKEN: xxx
WEBHOOK_SECRET: xxx
```

### With `environment`

Example with `environment` option:
```yaml
services:
  app:
    environment:
      GIT_ACCESS_TOKEN: xxx
      WEBHOOK_SECRET: xxx
```
