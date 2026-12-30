# container-stack

Rootless-first container infrastructure stack.

## Table of Contents

- [Security](#security)
- [Install](#install)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Security

- **Docker socket isolation:** `socket-proxy` ([Tecnativa/docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy)) exposes read-only container and network metadata (`POST=0`) to `traefik` over an `internal: true` network, following the [Traefik Docker Provider security recommendations](https://doc.traefik.io/traefik/providers/docker/#docker-api-access).
- **Network separation:** `traefik` and HTTP-routed services share the `proxy` bridge network; non-HTTP workloads run on their own isolated networks.
- **Container hardening:** Services drop all Linux capabilities (`cap_drop: [ALL]`), enforce `no-new-privileges:true`, run unprivileged on the host (rootless Podman maps container UID `0` to the host user; managed-volume services like `fluxer` run as `65532:65532`), and mount a read-only root filesystem where supported.
- **TLS:** Traefik uses [Let's Encrypt](https://letsencrypt.org/) production by default with [Cloudflare DNS-01](https://go-acme.github.io/lego/dns/cloudflare/) wildcard issuance ([Traefik ACME](https://doc.traefik.io/traefik/https/acme/)), with the [staging environment](https://letsencrypt.org/docs/staging-environment/) available as an optional toggle.

## Install

### Dependencies

#### Podman Rootless (Recommended)

1. Allow unprivileged users to bind ports 80 and 443 (see [Podman rootless tutorial](https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md)):
   ```sh
   echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/90-containers.conf
   sudo sysctl --system
   ```
2. Enable the user Podman socket, `podman-restart.service` (so `restart: unless-stopped` containers survive host reboots), and systemd lingering (see [podman-system-service(1)](https://docs.podman.io/en/latest/markdown/podman-system-service.1.html) and [podman-start(1)](https://docs.podman.io/en/latest/markdown/podman-start.1.html)):
   ```sh
   systemctl --user enable --now podman.socket podman-restart.service
   sudo loginctl enable-linger "$USER"
   ```
   `traefik/compose.yaml` mounts `${XDG_RUNTIME_DIR}/podman/podman.sock` automatically.

#### Docker Rootful

Create `compose.override.yaml` at the repository root to override the socket mount (and non-root `user:` for any service using `user: "0:0"` for rootless host-UID mapping):
```yaml
services:
  socket-proxy:
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

#### Firewall

Open `80/tcp`, `443/tcp`, and `443/udp` (HTTP/3) for Traefik, plus any additional ports published directly by individual service stacks.

### Secrets and Configuration

1. **Traefik (required)**
   - Create a Cloudflare API token with **Zone → DNS → Edit** for your zone and store it in `traefik/secrets/cf_dns_api_token`:
     ```sh
     printf '%s' 'YOUR_CLOUDFLARE_API_TOKEN' > traefik/secrets/cf_dns_api_token
     chmod 600 traefik/secrets/cf_dns_api_token
     ```
   - Set your ACME email and domain in `traefik/traefik.yml`.
   - Create `traefik/letsencrypt` owned by your user (`chmod 600` on `acme.json` if migrating an existing file).

2. **Service Stacks**
   - For any service with a `.env.example`, copy it to `.env` in the same directory and fill in the required values:
     ```sh
     cp <service>/.env.example <service>/.env
     ```
   - For any service using file-based secrets (`<service>/compose.yaml` `secrets:` block), create the corresponding file under `<service>/secrets/` with `chmod 600`.
   - For any service using host bind mounts, ensure the host directory is owned by your host user (on rootless Podman) or by the container's `user:` UID on Docker rootful.

## Usage

The root `compose.yaml` uses [Compose `include`](https://docs.docker.com/compose/how-tos/multiple-compose-files/include/) so all stacks can be managed together or individually (`podman compose` or `docker compose`):

```sh
podman compose up -d
podman compose down
```

Manage individual services from the root or from each service directory:

```sh
podman compose up -d <service>
podman compose stop <service>
```

### Switching to Let's Encrypt Staging (Optional)

1. In `traefik/traefik.yml`, comment out the production `caServer` line and uncomment the staging `caServer` line.
2. Remove the existing `acme.json` and restart Traefik:
   ```sh
   podman compose stop traefik
   rm traefik/letsencrypt/acme.json
   podman compose up -d traefik
   ```

## Contributing

Issues and pull requests are welcome.

## License

[Apache-2.0](LICENSE)
