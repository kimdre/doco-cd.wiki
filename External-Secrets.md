External secrets are secrets that are stored in an external secret management service and fetched during a deployment by Doco-CD.
This allows you to keep your secrets out of your version control system and manage them in a secure way.

# Supported External Secret Providers

| Provider                                                | More Information                                                                      |
|---------------------------------------------------------|---------------------------------------------------------------------------------------|
| [AWS Secrets Manager](#aws-secrets-manager)             | https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html                |
| [Bitwarden Secrets Manager](#bitwarden-secrets-manager) | https://bitwarden.com/products/secrets-manager/                                       |
| [1Password](#1password)                                 | https://1password.com                                                                 |
| [Infisical](#infisical)                                 | https://infisical.com/                                                                |
| [OpenBao](#openbao)                                     | https://openbao.org/                                                                  |
| [Webhook](#webhook)                                     | Fetch secrets from any remote service via HTTP requests with a flexible configuration |

Additional external secret providers may be supported in the future. If you have a specific provider in mind, please open an issue or submit a pull request.

# Setting up an External Secret Provider

To use an external secret provider, you need to configure the environment variables for the provider you want to use.

## AWS Secrets Manager

To use AWS Secrets Manager, you need to set the following environment variables:

Create an access token via IAM, see https://repost.aws/knowledge-center/create-access-key

| Key                                      | Value                                                                    |
|------------------------------------------|--------------------------------------------------------------------------|
| `SECRET_PROVIDER`                        | `aws_sm`                                                                 |
| `SECRET_PROVIDER_REGION`                 | AWS Region to use, e.g. `eu-west-1`                                      |
| `SECRET_PROVIDER_ACCESS_KEY_ID`          | Access key ID of an IAM user with access to AWS Secrets Manager          |
| `SECRET_PROVIDER_SECRET_ACCESS_KEY`      | Secret access key of an IAM user with access to AWS Secrets Manager      |
| `SECRET_PROVIDER_SECRET_ACCESS_KEY_FILE` | Path to the file containing the secret access token inside the container |

**Deployment configuration**

Add a mapping/reference between the environment variable you want to set in the docker compose project/stack and the ARN of the secret in AWS Secrets Manager.

Secrets can be retrieved in two ways:
- As clear text/plain string: `arn:aws:secretsmanager:region:account-id:secret:secret-name`
- With a path to the value (Used if the secret contains a JSON): `arn:aws:secretsmanager:region:account-id:secret:secret-name/item`

For example in your account `1234567890`, the secret `myapp` in the region `eu-west-1` contains this JSON value: `{"username":"foo","password":"bar"}`

If you want to get the secret value of the `password` field, use the ARN in addition with a slash (`/`) and the field name/key as the path: `arn:aws:secretsmanager:eu-west-1:1234567890:secret:myapp/password`.

> [!NOTE]  
> Without specifying a path, the entire JSON gets returned as a single string (see example below).

For example in your `.doco-cd.yml`:

```yaml
external_secrets:
  JSON_STRING: "arn:aws:secretsmanager:eu-west-1:1234567890:secret:myapp"  # '{"username":"foo","password":"bar"}'
  APP_PASSWORD: "arn:aws:secretsmanager:eu-west-1:1234567890:secret:myapp/password" # bar
```

## Bitwarden Secrets Manager

>  [!IMPORTANT]  
> Bitwarden Secrets Manager is not available in images for ARMv7 architectures (e.g. Raspberry Pi OS 32-bit).

To use Bitwarden Secrets Manager, you need to set the following environment variables:

| Key                                 | Value                                                                                                                                                                               | Default                                |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------|
| `SECRET_PROVIDER`                   | `bitwarden_sm`                                                                                                                                                                      |                                        |
| `SECRET_PROVIDER_API_URL`           | US: `https://vault.bitwarden.com/api`</br> EU: `https://vault.bitwarden.eu/api`                                                                                                     | `https://vault.bitwarden.com/api`      |
| `SECRET_PROVIDER_IDENTITY_URL`      | US: `https://vault.bitwarden.com/identity`</br> EU: `https://vault.bitwarden.eu/identity`                                                                                           | `https://vault.bitwarden.com/identity` |
| `SECRET_PROVIDER_ACCESS_TOKEN`      | Access token of a machine account, see the docs for [machine accounts](https://bitwarden.com/help/machine-accounts/) and [access-tokens](https://bitwarden.com/help/access-tokens/) |                                        |
| `SECRET_PROVIDER_ACCESS_TOKEN_FILE` | Path to the file containing the access token inside the container                                                                                                                   |                                        |

**Deployment configuration**

Add a mapping/reference between the environment variable you want to set in the docker compose project/stack and the ID of the secret in Bitwarden Secrets Manager.

For example in your `.doco-cd.yml`:

```yaml
name: myapp
external_secrets:
  DB_PASSWORD: 138e3a97-ed58-431c-b366-b35500663411
```

## 1Password

To use 1Password, you need to set the following environment variables:

| Key                                 | Value                                                                                                                                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SECRET_PROVIDER`                   | `1password`                                                                                                                                                                                                                        |
| `SECRET_PROVIDER_ACCESS_TOKEN`      | Access token of a service account, see [the docs](https://developer.1password.com/docs/service-accounts/security/) and [here](https://developer.1password.com/docs/sdks/setup-tutorial/#part-1-set-up-a-1password-service-account) |
| `SECRET_PROVIDER_ACCESS_TOKEN_FILE` | Path to the file containing the access token inside the container                                                                                                                                                                  |

> [!NOTE]  
> The start time and memory usage of the doco-cd container, as well as the runtime of a job, can increase significantly when using this secret provider.

**Deployment configuration**

Add a mapping/reference between the environment variable you want to set in the docker compose project/stack and the URI to the secret in 1Password.

See their docs for the correct syntax and how to get a secret reference of your secret: https://developer.1password.com/docs/cli/secret-reference-syntax/

A valid secret reference should use the syntax:
`op://<vault>/<item>/[section/]<field>`

To get a one-time password, append the `?attribute=otp` query parameter to a secret reference that points to a one-time password field in 1Password:
`op://<vault>/<item>/[section/]one-time password?attribute=otp`

> [!Important]  
> Machine accounts can only access vaults for which you have granted read permissions during creation. The default `Personal` vault can't be access by machine accounts!

For example in your `.doco-cd.yml`:

```yaml
name: myapp
external_secrets:
  DB_PASSWORD: "op://vault/item/field"
```

## Infisical

To use Infisical, you need to set the following environment variables:

| Key                                  | Value                                                                                                                                                    |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SECRET_PROVIDER`                    | `infisical`                                                                                                                                              |
| `SECRET_PROVIDER_SITE_URL`           | The URL of the Infisical site (e.g. `https://app.infisical.com`, `https://eu.infisical.com` or your self-hosted instance URL)                            |
| `SECRET_PROVIDER_CLIENT_ID`          | The Client ID of a machine account, see the docs for [machine accounts](https://infisical.com/docs/documentation/platform/identities/machine-identities) |
| `SECRET_PROVIDER_CLIENT_SECRET`      | The Client Secret of a machine account ([Universal Auth](https://infisical.com/docs/documentation/platform/identities/universal-auth))                   |
| `SECRET_PROVIDER_CLIENT_SECRET_FILE` | Path to the file containing the client secret inside the container                                                                                       |

**Deployment configuration**

Add a mapping/reference between the environment variable you want to set in the docker compose project/stack and the reference to the secret in Infisical.

A valid secret reference should use the syntax:
`projectId:env:[/some/path/]key`

> [!Important]  
> Machine accounts can only access projects for which you have granted read permissions.

For example in your `.doco-cd.yml`:

```yaml
name: myapp
external_secrets:
  TEST_PASSWORD: 0db45926-c97c-40d4-a3aa-fefd5d5fb492:dev:DATABASE_URL
  OTHER_PASSWORD: "0db45926-c97c-40d4-a3aa-fefd5d5fb492:dev:/Test/Sub/TEST_SECRET"
  USERNAME: 0db45926-c97c-40d4-a3aa-fefd5d5fb492:dev:Test/Sub/TEST_SECRET
```

## OpenBao

To use OpenBao, you need to set the following environment variables:

| Key                                 | Value                                                           |
|-------------------------------------|-----------------------------------------------------------------|
| `SECRET_PROVIDER`                   | `openbao`                                                       |
| `SECRET_PROVIDER_SITE_URL`          | The URL of the OpenBao instance                                 |
| `SECRET_PROVIDER_ACCESS_TOKEN`      | Access token for authenticating with the secret provider        |
| `SECRET_PROVIDER_ACCESS_TOKEN_FILE` | Path to a file containing the access token inside the container |

**Deployment configuration**

Add a mapping/reference between the environment variable you want to set in the docker compose project/stack and the reference to the key-value secret in OpenBao.

By default, the root namespace is used (`root` or `/`), but you can specify a different namespace by adding it as the first part of the reference.

- A valid key-value secret reference should use the syntax: `kv:<namespace(optional)>:<secretEngine>:<secretName>:<key>`
- A valid PKI certificate reference should use the syntax: `pki:<namespace(optional)>:<secretEngine>:<commonName>`

Examples of valid references:
- `kv:prod-secrets:db-prod:username` &rarr; Fetches the `username` key from the `db-prod` key-value secret in the `prod-secrets` secret engine in the `root` namespace.
- `kv:root:prod-secrets:db-prod:username` &rarr; Same as above, explicitly specifying the `root` namespace.
- `kv:my-namespace:secret:api-keys:stripe` &rarr; Fetches the `stripe` key from the `api-keys` secret in the `secret` key-value secret engine in the `my-namespace` namespace.
- `pki:certs:myapp.example.com` &rarr; Fetches the certificate for the common name `myapp.example.com` from the `certs` pki secret engine in the `root` namespace.
- `pki:my-namespace:certs:myapp.example.com` &rarr; Fetches the certificate for the common name `myapp.example.com` from the `certs` pki secret engine in the `my-namespace` namespace.

For example in your `.doco-cd.yml`:

```yaml
name: myapp
external_secrets:
  DB_USERNAME: kv:secret:db-prod:username
  DB_PASSWORD: kv:secret:db-prod:password
  CERT: pki:pki:myapp.example.com
```

To use the certificate in your compose file, you can pass the value to a compose config:

```yaml
# docker-compose.yml
configs:
  myapp-example-com.crt:
    #environment: CERT  # Either pass the variable via the environment like this (without a $ sign)
    content: $CERT  # Or use the content field to directly inject the variable value to the config content

services:
  app:
    image: myapp:latest
    environment:
      DB_USERNAME: $DB_USERNAME
      DB_PASSWORD: $DB_PASSWORD
    configs:
      - source: myapp-example-com.crt
        target: /etc/ssl/certs/example.crt
```

## Webhook

To fetch secrets via the generic webhook provider, you need to set the following environment variables:

| Key                                   | Value                                                                                                                |
|---------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `SECRET_PROVIDER`                     | `webhook`                                                                                                            |
| `SECRET_PROVIDER_SITE_URL`            | URL [template][Golang Text Template] to query for secrets (required)                                                 |
| `SECRET_PROVIDER_RESULT_JMES_PATH`    | [JMESPath][] query to run against the webhook response (required)                                                    |
| `SECRET_PROVIDER_REQUEST_BODY`        | HTTP Body JSON [template][Golang Text Template] to send with requests                                                |
| `SECRET_PROVIDER_CUSTOM_HEADERS`      | JSON-encoded map of custom HTTP headers to include in requests (e.g. `{"X-Api-Key":"secret","Accept":"text/plain"}`) |
| `SECRET_PROVIDER_BEARER_TOKEN`        | Bearer token to send with the request in the Authorization header                                                    |
| `SECRET_PROVIDER_BEARER_TOKEN_FILE`   | Path to the file containing the authentication bearer token                                                          |
| `SECRET_PROVIDER_BASIC_USERNAME`      | Username for the Basic Auth scheme to send with the request in the *Authorization* header                            |
| `SECRET_PROVIDER_BASIC_USERNAME_FILE` | Path to the file containing the authentication username                                                              |
| `SECRET_PROVIDER_BASIC_PASSWORD`      | Password for the Basic Auth scheme to send with the request in the *Authorization* header                            |
| `SECRET_PROVIDER_BASIC_PASSWORD_FILE` | Path to the file containing the authentication password                                                              |

**Deployment configuration**

Add a mapping/reference between the environment variable you want to set in the docker compose project/stack and the ID of the secret the remote webhook provides.

For example in your `.doco-cd.yml`:

```yaml
name: myapp
external_secrets:
  DB_PASSWORD: this-can-be-included-in-the-request-as-remoteRef
```

Both the webhook URL and request body will be rendered as [Golang Text Template][], with the following template parameters:

| Key                   | Description                                                                                                                          |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `remoteRef`           | The secret ID as specified in the project definition                                                                                 |
| `bearerToken`         | The bearer token from the `SECRET_PROVIDER_BEARER_TOKEN` or `SECRET_PROVIDER_BEARER_TOKEN_FILE` configuration (empty string if not set) |

If no request body template (`SECRET_PROVIDER_REQUEST_BODY`) has been defined, the webhook service will receive a *HTTP GET* request;
otherwise a *POST* request is issued with the `Content-Type` header set to `application/json; charset=utf-8`. An `Accept` header with
the value `application/json` is included in either case.

An example setup for a webhook service providing secrets via HTTP GET requests:

```bash
SECRET_PROVIDER_SITE_URL="https://secrets.example.com/api/v1/secrets?ref={{ urlquery .remoteRef }}"
```

Alternatively if the service provides secrets for requests with the secret ID in the URL path:

```bash
SECRET_PROVIDER_SITE_URL="https://secrets.example.com/api/v1/secrets/{{.remoteRef}}.json"
```

An example setup for a webhook service providing secrets via HTTP POST requests:

```bash
SECRET_PROVIDER_SITE_URL="https://secrets.example.com/api/v1/secrets"
SECRET_PROVIDER_REQUEST_BODY="{\"secret\":\"{{.remoteRef}}\"}"
```

#### Bearer Token in Request Body

Some APIs require the bearer token to be included in the request body instead of in the `Authorization` header.
In such cases, you can use the `bearerToken` template parameter to include the token value in the request body:

```bash
SECRET_PROVIDER_SITE_URL="https://api.akeyless.io/v2/get-secret-value"
SECRET_PROVIDER_BEARER_TOKEN="your-token-here"
SECRET_PROVIDER_REQUEST_BODY="{\"secret_name\":\"{{.remoteRef}}\",\"auth_method_access_token\":\"{{.bearerToken}}\"}"
SECRET_PROVIDER_RESULT_JMES_PATH="value"
```

This allows you to securely pass the authentication token directly in the request payload to the secret provider service.

The response is parsed as *JSON* and the secret value is extracted from the data using a [JMESPath][] query.

Assuming the remote service responds with secret values using the following example, the desired
secret value can be extracted with the [JMESPath][] query `history[-1].value`:

```json
{
  "history": [
    {"changed": "1970-01-01T00:00:00Z", "value": "ChangeMe!", "comment": "initial password"},
    {"changed": "1980-01-01T00:00:00Z", "value": "example", "comment": "changed after leak"},
    {"changed": "1990-01-01T00:00:00Z", "value": "Example123!", "comment": "new and secure"}
  ]
}
```

[JMESPath]: https://jmespath.org/
[Golang Text Template]: https://pkg.go.dev/text/template

# Using External Secrets in Deployments

Doco-CD uses variable interpolation to replace variables in your Compose files with the values fetched from the external secret provider, see the [Compose file reference](https://docs.docker.com/reference/compose-file/interpolation/) for more information and examples.
For example with [Bitwarden Secrets Manager](#bitwarden-secrets-manager), if you want to use secrets named `DB_PASSWORD` and `LABEL_SECRET` in your Compose file, you can reference it like this:

```yaml
#.doco-cd.yml
name: myapp
external_secrets:
  DB_PASSWORD: a8f1e4eb-d76d-47b4-aa3c-103733e77fce
  LABEL_SECRET: cfd0c4a9-16d4-44c8-9a80-c6143a7c7b71
```

Then you can use the variable in your Compose file like this:

> [!Important]
> External secrets have a higher priority than variables set in a `.env` file or in the environment.
> If a variable is set in both an external secret and in a `.env` file, the value from the external secret will be used.

```dotenv
#.env
DB_PASSWORD=testpassword # This will be overridden by the external secret
DOMAIN=example.com
```

```yaml
#docker-compose.yml
services:
  app:
    image: myapp:latest
    environment:
      DATABASE_HOST: db
      DATABASE_USER: ${$DB_USER:-postgres} # You can also set a default value if the secret is missing
      DATABASE_PASSWORD: $DB_PASSWORD
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`myapp.${DOMAIN}`)"  # Note that DOMAIN is set in a local .env file and not fetched from the secret provider
  db:
    image: postgres:latest
    environment:
      POSTGRES_USER: ${$DB_USER:-postgres}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

This will result in the following docker-compose configuration being used during deployment:

```yaml
#docker-compose.yml
services:
  app:
    image: myapp:latest
    environment:
      DATABASE_HOST: db
      DATABASE_USER: postgres
      DATABASE_PASSWORD: supersecretpassword123 # Value of external secret fetched from Bitwarden Secrets Manager
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`myapp.example.com`)"  # Value from .env file
  db:
    image: postgres:latest
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: supersecretpassword123 # Value of external secret fetched from Bitwarden Secrets Manager
```
