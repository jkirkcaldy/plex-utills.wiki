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

In order to run any of the setup helpers or see any of the logs for what you should use in the config, you must edit the PLEX_URL and PLEX_TOKEN in the config file. Once you have set these, save the config file and restart your container. 

The container will run a python script to handle all the scripts. You can check the logs for any config errors and to view the output of all your scripts. 

