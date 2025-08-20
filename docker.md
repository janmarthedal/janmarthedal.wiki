## Managing images and containers

Remove all containers that have exited ([link](https://docs.docker.com/reference/cli/docker/container/rm/#remove-all-stopped-containers)):
```sh
docker ps --filter status=exited -q | xargs docker rm
```

Remove all dangling images:
```sh
docker images -f "dangling=true" -q | xargs docker rmi
```

## Running common services

Local postgres server:
```sh
docker run --env=POSTGRES_HOST_AUTH_METHOD=trust -p 5432:5432 -d postgres
```

```sh
docker run --name psql -p 5432:5432 -e POSTGRES_PASSWORD=pwd123 -d postgres:16
```
