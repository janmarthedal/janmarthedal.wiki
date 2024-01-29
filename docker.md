local postgres server:
```bash
docker run --env=POSTGRES_HOST_AUTH_METHOD=trust -p 5432:5432 -d postgres
```
