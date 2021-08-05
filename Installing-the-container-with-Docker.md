# Docker Compose
To run with docker compose you can use the example below:
```
version: "3"

services:
    plex-utills:
        image: jkirkcaldy/plex-utills
        container_name: plex-utills
        restart: unless-stopped
        volumes: 
            - <your Plex media directory>:/films
            - <your config location>:/config
        environment: 
            - TZ=Europe/London
```

Once the container has started you will need to navigate to the config directory and edit the config file. For docker you must leave the MOUNTEDPATH as `/films`

