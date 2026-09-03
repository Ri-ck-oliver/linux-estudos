# Docker Compose

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
```

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```
