## Available Settings

The docker compose deployment can be configured using the following settings:

> [!NOTE]
> Settings without a default value are required.

| Key               | Type    | Description                                                                                                                     | Default value            |
|-------------------|---------|---------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| `name`            | string  | Name of the deployed project / application.                                                                                     |                          |
| `reference`       | string  | Git reference to the deployment, e.g. branch `refs/heads/main` or tag `refs/tags/v1.0.0`                                        | `refs/heads/main`        |
| `compose_path`    | string  | Path to the `docker-compose.yml` file in the repository. <br/>[Go regex syntax](https://pkg.go.dev/regexp/syntax) is supported. | `docker-compose.y(a)?ml` |
| `skip_tls_verify` | boolean | Skip TLS verification when cloning the repository.                                                                              | `false`                  |

### Deploy configuration file

The configuration file path is by default `.compose-deploy.yaml` (The file can end with either `.yaml` or `.yml`).

You can change the name and path of the configuration file
by setting the `DEPLOYMENT_CONFIG_FILE_NAME` environment variable in the [application settings](https://github.com/kimdre/docker-compose-webhook/wiki/App-Settings#application-settings).

## Example settings usage 

### With default values

When using the default values, most settings can be omitted.

```yaml
name: some-project
```

### With custom values

```yaml
name: some-project
reference: refs/heads/other-branch
compose_path: dev.compose.yml
skip_tls_verify: false
```