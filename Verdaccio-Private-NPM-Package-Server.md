Create project folder
```bash
mkdir -p /opt/docker/verdaccio
```

Create folder for configs
```bash
mkdir -p /opt/docker/verdaccio/docker-reference/conf
```

Create config file `config.yaml`
```bash
nano /opt/docker/verdaccio/docker-reference/conf/config.yaml
```
```yaml
version: '3.8'

services:
  verdaccio:
    image: registry.4gms.com:5443/verdaccio:4.8.1
    networks:
      - node-network
    environment:
      - VERDACCIO_PORT=7080
    ports:
      - "7080:7080"
    volumes:
      - "./docker-reference/conf:/verdaccio/conf"
      - "verdaccio-storage:/verdaccio/storage"
      - "verdaccio-plugins:/verdaccio/plugins"

networks:
  node-network:

volumes:
  verdaccio-storage:
  verdaccio-plugins:
```

`docker-stack.yaml`
```yaml
version: '3.8'

services:
  verdaccio:
    image: registry.4gms.com:5443/verdaccio:4.8.1
    networks:
      - node-network
    environment:
      - VERDACCIO_PORT=7080
    ports:
      - "7080:7080"
    volumes:
      - "./docker-reference/conf:/verdaccio/conf"
      - "verdaccio-storage:/verdaccio/storage"
      - "verdaccio-plugins:/verdaccio/plugins"

networks:
  node-network:

volumes:
  verdaccio-storage:
  verdaccio-plugins:
```

Make sure that the config folder is accessible by user `verdaccio` or by anyone
```bash
chmod 755 /opt/docker/verdaccio/docker-reference/conf
chmod 644 /opt/docker/verdaccio/docker-reference/conf/config.yaml
```

```bash
docker stack deploy --compose-file docker-stack.yaml verdaccio
```