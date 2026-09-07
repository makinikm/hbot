# Hummingbot - HFT Trading Harness and Stack

A containerized mono-repo stack for deploying [Hummingbot](https://hummingbot.org/docs/) and its projects as a single compose with docker\podman (headless standalone).
_Tested and targeted at linux/aarch64_

__Repo__: [rad:z3fEKojyzjtQxZis8Xb39ZPaCCZJ](https://app.radicle.xyz/nodes/rosa.radicle.network/rad:z3fEKojyzjtQxZis8Xb39ZPaCCZJ)

### Components, images and repos:

* Backend API - hummingbot/hummingbot-api:latest  [https://github.com/hummingbot/hummingbot-api]
* Condor - oven/bun:1 + astral-sh/uv:python3.12  [https://github.com/hummingbot/condor]
* Gateway - hummingbot/gateway:latest  [https://github.com/hummingbot/gateway]
* Quants Lab - anaconda/miniconda:latest  [https://github.com/hummingbot/quants-lab]
* Dashboard - hummingbot/dashboard:latest  [https://github.com/hummingbot/dashboard] (officially deprecated in favor of Condor)
* MCP - hummingbot/hummingbot-mcp:latest  [https://github.com/hummingbot/mcp]

__Bringup:__
1) Clone the repo into a dir or mount writable by the containers:
```
  git clone --recurse-submodules -j4 https://rosa.radicle.network/z3fEKojyzjtQxZis8Xb39ZPaCCZJ.git hbot-stack
  cd hbot-stack && git submodule foreach ln -s ../.env .env
```
   (This also links the origin projects repo's .env files to the stack)

2) Fill in the `<comment>` values in .env example file, make sure the `".env"` symlink points to it
> Any settings or changes to subprojects config files should be done at this point (in respective dirs), these are mounted as volumes into the containers at build and runtime. After the build, modifying these files will require respective container restart, or rebuild.

3) Build and start the stack, e.g.:
```
docker-compose --file=hbot-compose.yml --env-file=hbot-hummingbot.env up --build
```

__Web ports:__
- Dashboard: `http://<container-host>:8501/`
- Condor web: `http://<container-host>:8088/`
- Mongo Express: `http://<container-host>:28081/`

For other exposed ports - see compose file.

__Updates:__
To update the stack files, containers and images to `latest`, among several possible methods, one could run:
`git pull`, `git submodule foreach git submodule update --remote --merge`, compose.. `stop`, `pull`, and `up --build`, preferably in that particular order.

