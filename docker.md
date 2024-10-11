## Managing images and containers

Remove all containers that have exited ([link](https://docs.docker.com/reference/cli/docker/container/rm/#remove-all-stopped-containers)):
```bash
docker ps --filter status=exited -q | xargs docker rm
```

Remove all dangling images:
```bash
docker images -f "dangling=true" -q | xargs docker rmi
```

## Running common services

Local postgres server:
```bash
docker run --env=POSTGRES_HOST_AUTH_METHOD=trust -p 5432:5432 -d postgres
```
