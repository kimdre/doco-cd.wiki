## Available Settings

The application can be configured using the following environment variables:

To configure a deployment, see the [deployment settings](Deploy-Settings).

See [Quickstart](Quickstart) to learn how to run the application.

> [!NOTE]
> Settings without a default value are required.

| Key                     | Type    | Description                                                                                                                   | Default value |
|-------------------------|---------|-------------------------------------------------------------------------------------------------------------------------------|---------------|
| `GIT_ACCESS_TOKEN`      | string  | Access token for cloning repositories (required for private repositories), see [Access Token Setup](Setup-Access-Token)       |               |
| `GIT_ACCESS_TOKEN_FILE` | string  | Path to the file containing the webhook secret (Mutually exclusive with `GIT_ACCESS_TOKEN`).                                  |               |
| `WEBHOOK_SECRET`        | string  | Secret that is used by webhooks for authentication to the application                                                         |               |
| `WEBHOOK_SECRET_FILE`   | string  | Path to the file containing the Git access token (Mutually exclusive with `WEBHOOK_SECRET`).                                  |               |
| `AUTH_TYPE`             | string  | AuthType is the type of authentication to use when cloning repositories and is added to the clone url before the access token | `oauth2`      |
| `TZ`                    | string  | The timezone used in the container and for timestamps in logs                                                                 | `UTC`         |
| `LOG_LEVEL`             | string  | Log level of the app. <br/>Possible values: `debug`, `info`, `warn`, `error`                                                  | `INFO`        |
| `HTTP_PORT`             | number  | Port on which the application will listen for incoming webhooks                                                               | `80`          |
| `SKIP_TLS_VERIFICATION` | boolean | Skip TLS verification when cloning repositories.                                                                              | `false`       |
| `DOCKER_QUIET_DEPLOY`   | boolean | Disable the status output of Docker Compose deployments (e.g. pull, create, start, healthy) in the application logs           | `true`        |

## Docker-specific Settings

Settings to configure the Docker client used by doco-cd to interact with the Docker daemon. 
By default, the Docker client will use the settings from the host system.

> [!NOTE]
> All of these settings are optional.

| Key                  | Type    | Description                                                                                                                                                                       |
|----------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `DOCKER_API_VERSION` | string  | Overwrites the API version that doco-cd will use to connect to the Docker Daemon (e.g. `"1.49"`)                                                                                  |
| `DOCKER_HOST`        | string  | The url that doco-cd will use to connect to the Docker Daemon (e.g. `tcp://192.168.0.10:2375`)                                                                                    |
| `DOCKER_TLS_VERIFY`  | boolean | Enable or disable TLS verification                                                                                                                                                |
| `DOCKER_CERT_PATH`   | string  | The directory from which to load the TLS certificates ("ca.pem", "cert.pem", "key.pem'). The directory has to be accessible from inside the container, e.g. by using a bind mount |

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
