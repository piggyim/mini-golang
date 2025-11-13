# mini-golang

A minimal fork of the [Docker Official Image](https://github.com/docker-library/official-images#what-are-official-images) for [`golang`](https://hub.docker.com/_/golang/), forked from [docker-library/golang](https://github.com/docker-library/golang).

## What is mini-golang?

This project provides minimal Go Docker images with additional variants like `stable-slim` and `stable-slim-cgodisabled` that are smaller than the official images while maintaining essential functionality.

### Key Features

- **Minimal base images**: Uses `debian:stable-slim` instead of full Debian images
- **CGO-disabled variant**: `stable-slim-cgodisabled` variant with only essential packages (ca-certificates, git, openssh-client)
- **Standard variants**: Supports all standard variants (bookworm, trixie, alpine, etc.)
- **Auto-generated**: Dockerfiles are generated from templates using `apply-templates.sh`

## Supported Variants

- `bookworm` - Debian Bookworm base
- `trixie` - Debian Trixie (testing) base
- `stable-slim` - Debian stable-slim with full development tools
- `stable-slim-cgodisabled` - Debian stable-slim with minimal packages for CGO-disabled Go
- `alpine3.21`, `alpine3.22` - Alpine Linux variants
- Windows variants (windowsservercore, nanoserver)

## Usage

```bash
# Build the image
docker build -t mini-golang:1.25-stable-slim ./1.25/stable-slim/

# Or use the generation script
./apply-templates.sh 1.25
```

## Maintenance

This is a community-maintained fork. For issues and contributions, please create issues and pull requests in this repository.

## Original Project

This project is forked from [docker-library/golang](https://github.com/docker-library/golang), the official Docker image for Go maintained by the Docker Community.
