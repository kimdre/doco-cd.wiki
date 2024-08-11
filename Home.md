## What is Doco CD?

**Doco CD** stands for ***Do**cker **Co**mpose **C**ontinuous **D**eployment* and is a lightweight GitOps tool 
that automatically deploys and updates Docker Compose projects via webhooks when a change is pushed to a Git repository.

You can think of it as a simple Portainer or ArgoCD alternative for Docker.

## Features

- **Simple setup**: Doco CD is easy to set up and use.
- **Secure**: The application runs with a minimal (distroless) image with minimal permissions and supports webhook authentication.
- **Flexible**: The deployments can be configured using a [deployment configuration](https://github.com/kimdre/doco-cd/wiki/Deploy-Settings) file.
- **Customizable**: The application can be configured using [environment variables](https://github.com/kimdre/doco-cd/wiki/App-Settings).
- **Lightweight**: The application is built in Go and has very small memory and CPU requirements.

## Getting Started

1. [Quickstart](https://github.com/kimdre/doco-cd/wiki/Quickstart) - Learn how to run the application.
2. [App Settings](https://github.com/kimdre/doco-cd/wiki/App-Settings) - Configure the application settings.
3. [Deploy Settings](https://github.com/kimdre/doco-cd/wiki/Deploy-Settings) - Configure the Docker Compose deployment in your repositories.
4. [Setup Access Token](https://github.com/kimdre/doco-cd/wiki/Setup-Access-Token) - Create an access token for the application.
5. [Setup Webhook](https://github.com/kimdre/doco-cd/wiki/Setup-Webhook) - Set up a webhook for your deployments.
6. [Tips and Tricks](https://github.com/kimdre/doco-cd/wiki/Tips-and-Tricks) - Some tips and tricks for using the application.
7. [Known Limitations](https://github.com/kimdre/doco-cd/wiki/Known-Limitations) - Learn about the limitations of the application.

## Supported Git Providers

- GitHub
- GitLab
- Gitea

## Releases and Changelog

See the [releases page](https://github.com/kimdre/doco-cd/releases) for release notes and changelogs.

## Image

You can find the Docker image on [GitHub Container Registry](https://github.com/kimdre/doco-cd/pkgs/container/doco-cd).

```sh
docker pull ghcr.io/kimdre/doco-cd:latest
```

## Community

- Ask questions on [GitHub Discussions](https://github.com/kimdre/doco-cd/discussions)
- Report bugs or suggest features by [opening an issue](https://github.com/kimdre/doco-cd/issues/new)
- Contribute by [opening a pull request](https://github.com/kimdre/doco-cd/pulls)
