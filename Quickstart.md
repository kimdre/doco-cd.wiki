You need to create an access token that doco-cd will use to authenticate with your Git provider (`GIT_ACCESS_TOKEN`).
See [Setup Access Token](Setup-Access-Token) to create this access token.

Create a docker compose file (usually with the name `docker-compose.yml`) with the following content:

### `docker-compose.yml` with environment variables
```yaml
services:
  app:
    container_name: doco-cd
    image: ghcr.io/kimdre/doco-cd:latest
    restart: unless-stopped
    ports:
      - "80:80"
    environment:
      GIT_ACCESS_TOKEN: xxx
      WEBHOOK_SECRET: xxx
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - data:/data

volumes:
  data:
```

Alternatively, you can create a `.env` file with the settings and use the `env_file` option instead of `environment` in the `docker-compose.yml` file.

### Example with a `.env` file
```yaml
GIT_ACCESS_TOKEN: xxx
WEBHOOK_SECRET: xxx
```

#### `docker-compose.yml` file with `.env` file
```yaml
services:
  app:
    container_name: doco-cd
    image: ghcr.io/kimdre/doco-cd:latest
    restart: unless-stopped
    ports:
      - "80:80"
    env_file:
      - .env
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - data:/data

volumes:
  data:
```


## Running the application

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

## Next steps

After you have set up the application, you can proceed with the following steps:

1. [App Settings](App-Settings) - Configure the application settings.
2. [Deploy Settings](Deploy-Settings) - Configure the Docker Compose deployment in your repositories.
3. [Webhook Setup](Setup-Webhook) - Set up a webhook for your deployments.