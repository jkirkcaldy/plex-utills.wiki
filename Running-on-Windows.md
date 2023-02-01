Plex-utills can be run on Windows using docker. 

The best option is to use docker compose which is included with docker for windows. 
Here is an example compose file to get you started:

```
version: "3"

services:
    plex-utills:
        image: jkirkcaldy/plex-utills
        container_name: plex-utills
        restart: unless-stopped
        volumes: 
            - <your config location>:/config
            - <your log location>:/logs
            ### WINDOWS ###
            - <your plex library>:/films:ro
        environment: 
            - TZ=Europe/London
        ports:
            - 80:80
```

That should work if your media is stored locally on your device. It is possible to use a network share for your plex media and pass that through to Plex-Utills. Though some additional steps must be taken. 

First you will need to create a network mount to pass through to Plex-Utills, open a cmd window as administrator then type the folowing:
```
$creds = Get-Credential

# This will open a popup where you put the credentials to the SMB share you are trying to map. If this doesn't work try adding LOCALHOST/ in front of your username

New-SmbGlobalMapping -RemotePath \\<fileserver>\<share> -Credential $creds -LocalPath G:
```
Be sure to change the file server to the correct information for your server/share. And you can change the drive letter to anything you like. 

It is best that you disconnect your plex share if it is already mounted before running this command as it probably won't work if you don't. You will still be able to access it once you've connected this way.

Once the drive is mounted you need to add the volume to the docker-compose file. Here is an example:

```
version: "3"

services:
    plex-utills:
        image: jkirkcaldy/plex-utills
        container_name: plex-utills
        restart: unless-stopped
        volumes: 
            - <your config location>:/config
            - <your log location>:/logs
            ### WINDOWS ###
            - films:/films
        environment: 
            - TZ=Europe/London
        ports:
            - 80:80
volumes: 
  films:
    driver: local
    driver_opts:
      type: cifs
      o: username=<username>,password=<password>,ro,domain=localhost
      device: "\\\\<IP address>\\<share>"
```

That should give you access to all your plex media inside plex-utills. 
