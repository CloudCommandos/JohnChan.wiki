`docker-stack.yaml`
```yaml
version: '3.8'

services:
  verdaccio:
    image: verdaccio/verdaccio:4.8.1
    networks:
      - node-network
    environment:
      - VERDACCIO_PORT=4873
    ports:
      - "4873:4873"
    volumes:
      - "verdaccio-storage:/verdaccio/storage"
      - "verdaccio-config:/verdaccio/conf"
      - "verdaccio-plugins:/verdaccio/plugins"
networks:
  node-network:

volumes:
  verdaccio-storage:
  verdaccio-config:
  verdaccio-plugins:
```

```bash
docker stack deploy --compose-file docker-stack.yaml verdaccio
```