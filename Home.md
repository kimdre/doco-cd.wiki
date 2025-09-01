<img src="https://raw.githubusercontent.com/wiki/kimdre/doco-cd/images/doco-cd_logo.svg?t=20250714" alt="Doco CD Logo" height="48px" />

# What is Doco CD?

**Doco-CD** stands for ***Do**cker **Co**mpose **C**ontinuous **D**eployment* and is a lightweight GitOps tool 
that automatically deploys and updates Docker Compose projects and Swarm stacks via webhooks or polling when a change is pushed to a Git repository.

You can think of it as a simple Portainer or ArgoCD alternative for Docker.

# Features

- **Simple setup**: Doco CD is easy to set up and use.
- **Secure**: The application runs with a minimal (distroless) image and supports webhook authentication and data encryption with [SOPS](https://getsops.io/).
- **Customizable**: The application can be configured using [environment variables](App-Settings).
- **Flexible**: The deployments can be configured using a [deployment configuration](Deploy-Settings) file.
- **Lightweight**: The application is built in Go and has tiny memory and CPU requirements.

Doco-CD supports both Docker Compose projects and Swarm stacks in [Swarm mode](Swarm-Mode).

# Getting Started

1. [Quickstart](Quickstart) - Learn how to run the application.
2. [App Settings](App-Settings) - Configure the application settings.
3. [Deploy Settings](Deploy-Settings) - Configure the Docker Compose deployment in your repositories.
4. [Setup Access Token](Setup-Access-Token) - Create an access token for the application.
5. [Setup Webhook](Setup-Webhook) - Set up a webhook for your deployments.
6. [Tips and Tricks](Tips-and-Tricks) - Some tips and tricks for using the application.
7. [Known Limitations](Known-Limitations) - Learn about the limitations of the application.

# Supported Git Providers

- GitHub
- GitLab
- Gitea
- Forgejo

# Releases and Changelog

[![GitHub Release](https://img.shields.io/github/v/release/kimdre/doco-cd?include_prereleases&sort=semver&display_name=release&style=flat-square&label=Latest%20Version&color=%234CBB17)](https://github.com/kimdre/doco-cd/releases)
![GitHub Release Date](https://img.shields.io/github/release-date/kimdre/doco-cd?style=flat-square&label=Release%20Date&color=%234CBB17)

See the [releases page](https://github.com/kimdre/doco-cd/releases) for release notes and changelogs.

# Image

You can find the Docker image in the [GitHub Container Registry](https://github.com/kimdre/doco-cd/pkgs/container/doco-cd).

```sh
docker pull ghcr.io/kimdre/doco-cd:latest
```

# Community

- Ask questions on [GitHub Discussions](https://github.com/kimdre/doco-cd/discussions)
- Report bugs or suggest features by [opening an issue](https://github.com/kimdre/doco-cd/issues/new)

## Contributing

Contributions are welcome! Please see the [contributing guidelines](https://github.com/kimdre/doco-cd/blob/main/CONTRIBUTING.md) for more information.
