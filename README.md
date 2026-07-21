# Hummingbot - HFT Trading Harness and Stack

A containerized mono-repo stack for deploying [Hummingbot](https://hummingbot.org/docs/) and its projects as a single compose with docker\podman (headless standalone).
_Tested on deb aarch64_

**Repo**: [rad:z3fEKojyzjtQxZis8Xb39ZPaCCZJ](https://app.radicle.xyz/nodes/rosa.radicle.network/rad:z3fEKojyzjtQxZis8Xb39ZPaCCZJ)

### Components - images  [repos]:

* Backend API - hummingbot/hummingbot-api:latest  [https://github.com/hummingbot/hummingbot-api]
* Condor - oven/bun:1 + astral-sh/uv:python3.12  [https://github.com/hummingbot/condor]
* Gateway - hummingbot/gateway:latest  [https://github.com/hummingbot/gateway]
* Quants Lab - anaconda/miniconda:latest  [https://github.com/hummingbot/quants-lab]
* Dashboard - hummingbot/dashboard:latest  [https://github.com/hummingbot/dashboard]

Bringup:
1) Clone the repo into a dir or mount writable by the containers
2) Fill in the '<>' values in .env example file, make sure the ".env" symlink to it is set properly
3) Build and start the stack, e.g.:
```
docker compose --file=hbot-compose.yml --env-file=hbot-hummingbot.env up --build
```

Web ports:
- Dashboard: http://<container-host>:8501/
- Condor web: http://<container-host>:8088/
- Mongo Express: http://<container-host>:28081/

For the rest of exposed ports - see compose file...

