This small tutorial shows how to install ejabberd and mod_pubsub_serverinfo for testing purposes using Docker.

- Install docker and docker-compose

- Write this file and name it `docker-compose.yml`:

```yaml
version: '3.7'

services:

  main:
    image: ghcr.io/processone/ejabberd
    container_name: ejabberd
    environment:
      - CTL_ON_CREATE=modules_update_specs ;
                      module_install mod_pubsub_serverinfo ;
                      register admin localhost pass
    ports:
      - "5222:5222"
      - "5269:5269"
      - "5280:5280"
      - "5443:5443"
```

- Create the container and start it:

```
docker-compose up
```

- Now that ejabberd is running with the module installed, let's add the module to the configuration file:

```
docker exec -it ejabberd sed -i 's|modules:|modules:\n  mod_pubsub_serverinfo: {}|' /opt/ejabberd/conf/ejabberd.yml
```

- And reload the configuration:

```
docker exec -it ejabberd ejabberdctl reload_config
```

- Start any XMPP client, login to account admin@localhost with password `pass` and check the feature works correctly.