There are two ways to run this application:

## With non-root user (recommended)

Deploy the application with the default non-root user by specifying the `group_add` option in the `docker-compose.yml` file.  

> [!TIP]
> The `group_add` option is used to add groups to the user inside the container.

The non-root user usually does not have the required group to access the Docker socket and the group id may vary, 
so you will need to add the group to the user yourself.

You can find the required group id in the logs by running the application without this option or when a wrong group id is specified.
If the error is not shown in the logs, you already have the correct group id specified.

Alternatively, you can run `stat -c %g /var/run/docker.sock` on the docker host to get the group id.

### `docker-compose.yml`
```yaml
services:
  app:
    container_name: docker-compose-webhook
    image: ghcr.io/kimdre/docker-compose-webhook:latest
    restart: unless-stopped
    ports:
      - "80:80"
    environment:
      GIT_ACCESS_TOKEN: xxx
      WEBHOOK_SECRET: xxx
    group_add:
      - "971"  # change to the docker group id shown in the app error logs or in the output of `ls -l /var/run/docker.sock`
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

## With root user

Deploy the application with the root user by specifying the `user` option in the `docker-compose.yml` file.

> [!TIP]
> The `user` option is used to specify the user inside the container and can be either a username (e.g. _root_) or a user id (e.g. _1000_).

### `docker-compose.yml`
```yaml
services:
  app:
    container_name: docker-compose-webhook
    image: ghcr.io/kimdre/docker-compose-webhook:latest
    restart: unless-stopped
    ports:
      - "80:80"
    environment:
      GIT_ACCESS_TOKEN: xxx
      WEBHOOK_SECRET: xxx
    user: root
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

## Running the application

After you have set up the `docker-compose.yml` file, you can run the application with the following command:

```sh
docker compose up -d
```

To be able to reach the application via SaaS products like Github or Gitlab, you need to expose the application to the internet.
You can use a reverse proxy like [NGINX](https://www.nginx.com/), [Traefik](https://traefik.io) or [Caddy](https://caddyserver.com) for this purpose.
