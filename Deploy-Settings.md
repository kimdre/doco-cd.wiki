## Available Settings

The docker compose deployment can be configured inside the [deployment configuration file](#deployment-configuration-file) using the following settings:

> [!NOTE]
> Settings without a default value are required.

| Key                | Type             | Description                                                                                                                                                                    | Default value                                                          |
|--------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| `name`             | string           | Name of the deployed project / application.                                                                                                                                    |                                                                        |
| `reference`        | string           | Git reference to the deployment, e.g. branch `refs/heads/main` or tag `refs/tags/v1.0.0`                                                                                       | `refs/heads/main`                                                      |
| `working_dir`      | string           | The working directory for the deployment.                                                                                                                                      | `.`                                                                    |
| `compose_files`    | array of strings | List of docker-compose and overwrite files to use (in descending order, first file gets read first and following files overwrite previous configs). Unknown files get skipped. | `[compose.yaml, compose.yml, docker-compose.yml, docker-compose.yaml]` |
| `skip_tls_verify`  | boolean          | Skip TLS verification when cloning the repository.                                                                                                                             | `false`                                                                |
| `remove_orphans`   | boolean          | Remove containers for services that are not (or no longer) defined in the Compose file.                                                                                        | `true`                                                                 |
| `force_recreate`   | boolean          | Forces the recreation/redeployment of containers even if the configuration has not changed.                                                                                    | `false`                                                                |
| `force_image_pull` | boolean          | Always pulls the latest version of the image tags you've specified if a newer version is available.                                                                            | `false`                                                                |
| `timeout`          | number           | The time in seconds to wait for the deployment to finish in seconds before timing out.                                                                                         | `300`                                                                  |

### Deployment configuration file

The deployment configuration file must be placed in the root of your repository and named one of the following:

- `.compose-deploy.yaml`
- `.compose-deploy.yml`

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
compose_files: 
  - prod.compose.yml
  - service-overwrite.yml
skip_tls_verify: false
```