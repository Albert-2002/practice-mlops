# Docker Cheat Sheet

"All" Docker commands would be several hundred lines, so this covers everything you'll realistically use, grouped by task. Anything else is a `docker COMMAND --help` away.

## Containers: run

```bash
docker run IMAGE                          # run (foreground)
docker run -d IMAGE                       # detached (background)
docker run -it IMAGE bash                 # interactive terminal
docker run --rm IMAGE                     # auto-delete on exit
docker run --name NAME IMAGE              # give it a name
docker run -p 8080:80 IMAGE               # publish port host:container
docker run -P IMAGE                       # publish all exposed ports to random host ports
docker run -e KEY=value IMAGE             # environment variable
docker run --env-file .env IMAGE          # load env vars from a file
docker run -v mydata:/data IMAGE          # named volume
docker run -v $(pwd):/app IMAGE           # bind mount current folder
docker run -v $(pwd):/app:ro IMAGE        # bind mount, read-only
docker run --network NET IMAGE            # attach to a network
docker run --restart=unless-stopped IMAGE # restart policy (no, on-failure, always, unless-stopped)
docker run --memory=512m --cpus=1 IMAGE   # resource limits
docker run --user 1000:1000 IMAGE         # run as a specific user
docker run -w /app IMAGE                  # set working directory
docker run --entrypoint sh IMAGE          # override the entrypoint
docker create IMAGE                       # create without starting
```

## Containers: manage

```bash
docker ps                      # running containers
docker ps -a                   # all, including stopped
docker ps -q                   # IDs only
docker start NAME              # start a stopped container
docker stop NAME               # graceful stop (SIGTERM, then SIGKILL)
docker restart NAME
docker pause NAME              # freeze processes
docker unpause NAME
docker kill NAME               # immediate stop (SIGKILL)
docker rm NAME                 # delete a stopped container
docker rm -f NAME              # force-delete (even if running)
docker rename OLD NEW
docker update --restart=no NAME   # change settings of a live container
docker wait NAME               # block until it exits
```

## Containers: inspect and debug

```bash
docker logs NAME               # output
docker logs -f NAME            # follow live
docker logs --tail 50 NAME     # last 50 lines
docker logs --since 10m NAME   # last 10 minutes
docker exec -it NAME bash      # shell inside a running container (use sh if no bash)
docker exec NAME ls /app       # run a single command
docker attach NAME             # attach to the main process (Ctrl+P, Ctrl+Q to detach)
docker inspect NAME            # full JSON details
docker inspect -f '{{.NetworkSettings.IPAddress}}' NAME   # one field
docker top NAME                # processes inside
docker stats                   # live CPU/memory (all containers)
docker stats --no-stream       # one snapshot
docker port NAME               # port mappings
docker diff NAME               # files changed in the container
docker events                  # live stream of Docker events
docker cp NAME:/path/file .    # copy file out of a container
docker cp file NAME:/path/     # copy file into a container
```

## Images

```bash
docker images                  # list local images (also: docker image ls)
docker images -a               # include intermediate layers
docker pull IMAGE:TAG          # download
docker push USER/IMAGE:TAG     # upload to a registry
docker search TERM             # search Docker Hub
docker rmi IMAGE               # delete an image
docker rmi -f IMAGE            # force
docker tag SRC:TAG DEST:TAG    # add another name/tag
docker history IMAGE           # layers and sizes
docker inspect IMAGE
docker save -o img.tar IMAGE   # export image to a tar file
docker load -i img.tar         # import from a tar file
docker export NAME > c.tar     # export a container's filesystem
docker import c.tar NAME:TAG   # import a filesystem as an image
docker commit NAME NEW:TAG     # make an image from a container (avoid; use Dockerfiles)
```

## Building

```bash
docker build -t NAME:TAG .                  # build from ./Dockerfile
docker build -f other.Dockerfile -t NAME .  # use a different file
docker build --no-cache -t NAME .           # ignore the layer cache
docker build --build-arg KEY=value -t NAME .
docker build --target STAGE -t NAME .       # stop at a multi-stage build stage
docker build --platform linux/amd64 -t NAME .
docker buildx build ...                     # BuildKit builder (multi-platform, etc.)
docker buildx ls
```

## Dockerfile instructions

```dockerfile
FROM python:3.12-slim          # base image
FROM node:22 AS builder        # named stage (multi-stage builds)
WORKDIR /app                   # set working directory
COPY src dest                  # copy from build context
COPY --from=builder /app/out . # copy from another stage
ADD src dest                   # like COPY, plus URLs and tar extraction (prefer COPY)
RUN pip install -r req.txt     # run at build time
ENV KEY=value                  # environment variable (persists in the image)
ARG VERSION=1.0                # build-time variable only
EXPOSE 8080                    # document the port
USER appuser                   # switch user
VOLUME /data                   # declare a mount point
LABEL key="value"              # metadata
HEALTHCHECK CMD curl -f http://localhost:8080/ || exit 1
ENTRYPOINT ["python"]          # fixed command
CMD ["app.py"]                 # default args / command
```

Use the JSON (exec) form for `CMD` and `ENTRYPOINT`, as shown.

## Volumes

```bash
docker volume create NAME
docker volume ls
docker volume inspect NAME
docker volume rm NAME
docker volume prune            # remove unused volumes
```

## Networks

```bash
docker network create NET
docker network ls
docker network inspect NET
docker network connect NET NAME      # attach a running container
docker network disconnect NET NAME
docker network rm NET
docker network prune
```

Containers on the same user-defined network reach each other by name.

## Docker Compose

```bash
docker compose up                # create and start (foreground)
docker compose up -d             # detached
docker compose up -d --build     # rebuild images first
docker compose down              # stop and remove containers and networks
docker compose down -v           # ...and volumes
docker compose ps                # service status
docker compose logs -f SERVICE   # follow logs
docker compose exec SERVICE bash # shell into a service
docker compose run --rm SERVICE CMD   # one-off command
docker compose build             # build images
docker compose pull              # pull images
docker compose start | stop | restart [SERVICE]
docker compose config            # validate and show the merged config
docker compose -f other.yaml up  # use a different file
```

It's `docker compose` (space) in current versions. Older tutorials use `docker-compose`.

## Registries and login

```bash
docker login                     # Docker Hub
docker login quay.io             # another registry
docker logout
docker tag app:1.0 USER/app:1.0
docker push USER/app:1.0
docker pull USER/app:1.0
```

## Cleanup

```bash
docker system df                 # disk usage
docker container prune           # remove stopped containers
docker image prune               # remove dangling images
docker image prune -a            # remove all unused images
docker volume prune              # remove unused volumes
docker network prune             # remove unused networks
docker system prune              # containers + networks + dangling images
docker system prune -a --volumes # EVERYTHING unused (careful!)

docker rm -f $(docker ps -aq)    # delete ALL containers
docker rmi $(docker images -q)   # delete ALL images
```

## System and info

```bash
docker version                   # client and server versions
docker info                      # system-wide details
docker --help
docker COMMAND --help            # help for any command
```

## Handy formatting and filters

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker ps -f "status=exited"
docker ps -f "name=web"
docker images -f "dangling=true"
docker inspect -f '{{json .Config.Env}}' NAME
```

## Quick troubleshooting

| Symptom                       | Try                                                     |
| ----------------------------- | ------------------------------------------------------- |
| Container exits immediately   | `docker logs NAME`, `docker ps -a` (exit code)          |
| Can't reach the app           | Check `-p`, app bound to `0.0.0.0`, `docker port NAME`  |
| "Port already allocated"      | `ss -tlnp \| grep PORT`                                 |
| "Permission denied" on docker | Add yourself to the `docker` group, then log out and in |
| Changes not showing up        | Rebuild the image and recreate the container            |
| Disk full                     | `docker system df`, then prune                          |
