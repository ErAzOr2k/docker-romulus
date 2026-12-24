# Docker Romulus

The [Romulus](https://romulus.cc) ROM manager running in Wine,
accessible in the browser.

## Docker image

    ghcr.io/erazor2k/docker-romulus:latest

Dated tags are published as well and can be used for rollbacks.
AMD64 only. The image was previously published on Docker Hub as
`erazor/docker-romulus`.

## Installation

See `compose.yaml` for an example.

    docker compose up -d

## Environment variables

| Variable | Description | Default |
|---|---|---|
| USER_ID | User ID | 1000 |
| GROUP_ID | Group ID | 1000 |

## Security option

Current Docker versions block network calls of 32-bit programs. Wine
does not start without `seccomp:unconfined` (see `compose.yaml`). This
weakens the isolation of the container, so do not expose it to the
internet.

## Ports and volumes

| Port / path | Description |
|---|---|
| 5800 | Web interface |
| /config | Romulus configuration |

## Updates

GitHub Actions rebuilds and tests the image regularly.

    docker compose pull
    docker compose up -d
