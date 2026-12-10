# proxy-docker

A local setup where one Nginx container receives all traffic and forwards it to three other containers by hostname. Everything runs on HTTPS with a local certificate, and plain HTTP requests are redirected.

| Address | Container | What it serves |
|---------|-----------|----------------|
| https://blog.localhost | `blog` | Static page from `sitios/blog` |
| https://tienda.localhost | `tienda` | Static page from `sitios/tienda` |
| https://api.localhost | `api` | `traefik/whoami`, which echoes the request it receives |

## Layout

```
docker-compose.yml     services and the shared red_web network
proxy/default.conf     Nginx config: HTTP redirect and one HTTPS server per host
sitios/blog/           blog page
sitios/tienda/         store page
certs/                 local certificate and key (not in the repo)
```

Only the proxy publishes ports (80 and 443). The other containers are reachable only through it, over the `red_web` network.

## Requirements

- Docker with Compose v2
- [mkcert](https://github.com/FiloSottile/mkcert), or any other way to create a certificate for the three hostnames

## Setup

The `certs/` folder is ignored by git, so create your own certificate first:

```bash
mkdir certs
mkcert -install
mkcert -cert-file certs/local.pem -key-file certs/local-key.pem \
  blog.localhost api.localhost tienda.localhost
```

Then start everything:

```bash
docker compose up -d
```

Open any of the addresses above. Requests to `http://` go to the matching `https://` address.

To stop and remove the containers:

```bash
docker compose down
```

## Adding a site

1. Add a service to `docker-compose.yml` on the `red_web` network and add it to the proxy's `depends_on`.
2. Copy one of the HTTPS `server` blocks in `proxy/default.conf`, then change `server_name` and `proxy_pass`. Add the new hostname to the HTTP redirect block too.
3. Create a new certificate that includes the new hostname.
4. Run `docker compose up -d` again. Restart the proxy if it was already running.
