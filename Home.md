Welcome to the Docker Compose Webhook Wiki!

## What is Docker Compose Webhook?

**Docker Compose Webhook** is a lightweight GitOps tool that automatically deploys and updates Docker Compose services when a change is pushed to a Git repository.

The application listens for incoming HTTP requests (Webhooks) sent from a Git repository
and runs an automatic Docker Compose deployment for that repository when triggered.

> [!Important]
> This project currently is still in early development.  
> Feel free to share your ideas and opinions with me. :)

## Features

- **Simple setup**: Docker Compose Webhook is easy to set up and use.
- **Secure**: The application runs in with minimal (distroless) image with minimal permissions and supports webhook authentication.
- **Flexible**: The deployments can be configured using a [deployment configuration](https://github.com/kimdre/docker-compose-webhook/wiki/Deploy-Settings) file.
- **Customizable**: The application can be configured using [environment variables](https://github.com/kimdre/docker-compose-webhook/wiki/App-Settings).
- **Lightweight**: The application is built with Go and has a small footprint.

## Getting Started

1. [Quickstart](https://github.com/kimdre/docker-compose-webhook/wiki/Quickstart) - Learn how to run the application.
2. [App Settings](https://github.com/kimdre/docker-compose-webhook/wiki/App-Settings) - Configure the application settings.
3. [Deploy Settings](https://github.com/kimdre/docker-compose-webhook/wiki/Deploy-Settings) - Configure the Docker Compose deployment in your repositories.
4. [Access Token Setup](https://github.com/kimdre/docker-compose-webhook/wiki/Access-Token-Setup) - Create an access token for the application.
5. [Webhook Setup](https://github.com/kimdre/docker-compose-webhook/wiki/Webhook-Setup) - Set up a webhook for your deployments.

## Supported Git Providers

- GitHub
- GitLab
- Gitea

## Releases and Changelog

See the [releases page](https://github.com/kimdre/docker-compose-webhook/releases) for release notes and changelogs.

## Image

You can find the Docker image on [GitHub Container Registry](https://github.com/kimdre/docker-compose-webhook/pkgs/container/docker-compose-webhook).

```sh
docker pull ghcr.io/kimdre/docker-compose-webhook:latest
```

## Contributing

If you have any suggestions, feature requests, or want to contribute, feel free to open an issue or a pull request.
