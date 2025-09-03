# Gitea, Caddy, Docker

Whilst I have arranged this into a single compose file, I actually have caddy 
running separately due to having multiple services served through it.

I am only interested in accessing my services locally, or via VPN.

## Prerequisates

I am running this under MacOS.

You should:
  - have Docker installed.
  - have a domain registered and using CloudFlare for DNS resolution (Free tier is fine)
  - point this, or a subdomain, to your local IP address e.g. 192.168.1.100 (You can disable the proxy service).
    - replace `git.example.com` throughout with your (sub)domain.
  - generate an API key with the following permissions. (This should be inserted at the designated location in the Caddyfile.):
    - `Zone - Zone - Read`: Allows the token to Read DNS Zones
    - `Zone - DNS - Edit`: Allows the token to edit DNS records, which is required for the DNS-01 challenge.


## Installation

compose.yaml:
```compose.yaml
services:
  gitea:
    image: docker.gitea.com/gitea:1.24.5
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=mysql
      - GITEA__database__HOST=db:3306
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=gitea
      - GITEA__database__PASSWD={$DB_PASS}
    restart: unless-stopped
    networks:
      - gitea_network
      - gitea_internal
    volumes:
      - ./data:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    expose:
      - "3000"
    ports:
      - "2222:22"
    depends_on:
      - db

  db:
    image: docker.io/library/mysql:8
    restart: unless-stopped
    environment:
      - MYSQL_DATABASE=gitea
      - MYSQL_USER=gitea
      - MYSQL_ROOT_PASSWORD={$DB_PASS}
      - MYSQL_PASSWORD={$DB_PASS}
    networks:
      - gitea_internal
    volumes:
      - ./mysql:/var/lib/mysql

  caddy:
    image: ghcr.io/caddybuilds/caddy-cloudflare:latest
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - gitea_network

volumes:
  caddy_data:
    external: true
  caddy_config:

networks:
  gitea_network:
    external: true
  gitea_internal:
    external: false
```

Caddyfile:
```Caddyfile
(https) {
    tls {
        dns cloudflare <<CLOUDFLARE_API_KEY>>
        resolvers 1.1.1.1
    }
}

git.example.com {
    import https
    reverse_proxy gitea:3000
}
```

Generate db password, saving to .env file:
```shell
echo DB_PASS=`LC_ALL=C tr -dc 'A-Za-z0-9!?,' < /dev/urandom | head -c 16` >> .env
```

Create gitea_network (assuming it is set as external):
```shell
docker network create gitea_network
```

After running `docker compose up`, you should be able to access your Gitea instance through your domain, git.example.com.


## Setup

You should change the ssh port to 2222 (the host's port as per the compose file).

You can setup email settings, along with your initial, admin, user.

Once signed in, you will want to generate an ssh key. Follow the instructions to do so.

Instructions are for github.com. The only difference is that your `~/.ssh/config` file should eventually be something akin to:
```
Host git.example.com
  Port 2222
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

SSH links within the instance should be accurate, including the port number, and allow you to clone and commit as you see fit.

Happy Giteaing!!
