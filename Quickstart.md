# Prepare and deploy the application

Use this example [docker-compose.yml](https://github.com/kimdre/doco-cd/blob/main/docker-compose.yml) as your starting point.

##  Create a Git Access Token

You need to create an access token that doco-cd will use to authenticate with your Git provider (`GIT_ACCESS_TOKEN`).
See [Setup Access Token](Setup-Access-Token) to create this access token.

## Adjust the app settings

In the `environment` section of the `docker-compose.yml`:
- Set the `GIT_ACCESS_TOKEN` to the access token you just created.
- Set the `WEBHOOK_SECRET` to a random password, that will be used to authenticate webhooks.
  You can use tools like [pwgen](https://linux.die.net/man/1/pwgen) or [openssl](https://www.openssl.org/) to generate a random password.
  ```sh
  # Generate a random password with pwgen
  pwgen -s 40 1
  ```
  ```sh
  # Generate a random password with openssl
  openssl rand -base64 40
  ```

You can find all available settings on the [app settings](App-Settings) page.

### Usage with a `.env` file

Alternatively, you can create a `.env` file with the settings and use the `env_file` option instead of `environment` in the `docker-compose.yml` file.

```diff
services:
  app:
    ...
-    environment:
-      GIT_ACCESS_TOKEN: ${GIT_ACCESS_TOKEN}
-      WEBHOOK_SECRET: ${WEBHOOK_SECRET}
+    env_file:
+      - .env
...
```

Write the [app settings](App-Settings) in the `.env` file in the format `KEY=VALUE`:

```yaml
GIT_ACCESS_TOKEN=xxx
WEBHOOK_SECRET=xxx
```

# Running the application

After you have created the `docker-compose.yml` file, you can run the application with the following command:

```sh
docker compose up -d
```

You can check the logs of the application with the following command:

```sh
docker compose logs -f
```

To be able to reach the application via SaaS products like Github or Gitlab, you need to expose the http endpoint of the application to the internet.
You can use a reverse proxy like [NGINX](https://www.nginx.com/), [Traefik](https://traefik.io) or [Caddy](https://caddyserver.com) for this purpose.

## Notes for Podman users

If you are using Podman instead of Docker, you may need to adjust the `docker-compose.yml` file to use the Podman socket instead of the Docker socket:

```diff
services:
  app:
    ...
    volumes:
-      - /var/run/docker.sock:/var/run/docker.sock
+      - /var/run/podman/podman.sock:/var/run/docker.sock
    ...
```

## Notes about encrypted secrets

Doco-CD supports the encryption of sensitive data in your deployment files with [SOPS](https://getsops.io/).

See the [Encryption](Encryption) wiki page for more information on how to use SOPS with Doco-CD.

## Pulling images from a private registry

If you want to pull images from a private registry, see [Accessing private container registries](https://github.com/kimdre/doco-cd/wiki/Tips-and-Tricks#accessing-private-container-registries) in the wiki.

# Next steps

After you have set up the application, you can proceed with the following steps:

1. [Deploy Settings](Deploy-Settings) - Configure the Docker Compose deployment in your repositories.
2. [Webhook Setup](Setup-Webhook) - Set up a webhook for your deployments.