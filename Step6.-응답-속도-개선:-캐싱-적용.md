```yml
services:
  msa-practice-redis:
    image: redis:7.2.7
    container_name: msa-practice-redis
    ports:
      - "6380:6379"
    command: [
      "redis-server",
      "--save", "",
      "--appendonly", "no",
      "--loglevel", "notice",
      "--maxmemory", "256mb",
      "--maxmemory-policy", "allkeys-lru"
    ]
    healthcheck:
      test: [ "CMD", "redis-cli", "ping" ]
      interval: 30s
      timeout: 10s
      retries: 5

```
