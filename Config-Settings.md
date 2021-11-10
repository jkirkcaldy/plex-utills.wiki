A brief description on what the config options do. 

# Plex Connection
## Plex URL
This should be the IP or URL of your plex server. A local Ip address is best here. 
This should be in a url format, so it should include http:// and the port 
```
192.168.1.1
192.168.1.1:32400

# These are both incorrect

http://192.168.1.1:32400

#This is correct
```
## Plex Token
This is the token for your plex server. 
If you don't know how to get the token, [click here for instructions](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)


***

# Libraries

These are the library names as they appear in Plex. 
Whatever you put in this box is what you should enter into the config:
![plex-library](https://i.imgur.com/yBO6Gce.png)

Note that library names with spaces can cause issues. 

***

# Schedules
These are the times that you would like your scripts to run. They use the 24 hour format and must be written as HH:MM
These must contain a time, even if you don't want to use the scripts. So for any scripts you don't want to enable, leave the time as 00:00

# Backup and Restore Options
Things go wrong or people change their minds, this is why the backups exist. If you want to enable backups, the container must have write access to your plex media directories. 

If you have a highly curated poster art selectio for your libraries, I strongly reccomend that you enable backups. 

***

## Enable Poster Backups
By setting this to true, the scripts will take your currently selected posters and create a poster_bak.png file next to your media. This way you will be able to use the restore posters script should you wish to restore or use a different style banner. 

## Restore from TheMovieDb
If you couldn't create local backups, or didn't have it enabled and are daunted by the task of going through and manually restoring all your posters, this option may be for you. Set this to true and the script will find the poster art from TheMovieDb and restore your posters. 

If you want to use this option you will need to set up an account at [TheMovieDb](https://themoviedb.org) and enter your API key otherwise this will not work.

Note that if you set this option to True, the script will always try to restore your posters from the local backups first, then use TheMovieDb as a fallback. 

***

# Script Options

## Enable Global 4K poster script
This option simply enables the script, you need to one of the following options to true to for the script to actually do anything.

## Enable 4K Posters for Films
This will enable the 4K poster script for your films library. By default the script will add the full width 4K banner to your posters. 

## Enable 4K Posters for TV Shows
This works slightly differently to the Movie Posters as this adds the mini 4k banner to the episode thumbnails of your TV shows. It does it this way as you may have a mix of 4K and non 4K media in a season or show. 

## Select Mini 4k Posters
Set this to true and the script will use the mini 4k banner rather than the full width banner. 

## Enable HDR Banners
This will add a HDR banner to your media if HDR is avaiable. By default this will use the older style banner. This is for people who haven't or don't want to migrate to the new banner style.

## Use the New HDR Banners
Set this to true if you want to use the new HDR banner design. This can take a little longer to run as the script will scan your media to find out what type of HDR the film is using. It will then use one of three HDR banners. 
There is a seperate banner for HDR10 (or Standard HDR), HDR10+ and Dolby Vision. 

## Recreate HDR banners to use the Dolby Vision and HDR 10 banners
You will need to se this to true to use the Recreate HDR banners script. This will go through and migrate your posters from the old HDR banners to the new ones. 

## Enable 3D Posters
This will add a full width 3D banner to all the films in your 3D film library. Currently this only works on a library basis so it will only work if you have a separate 3D library.

## Select Mini 3D posters
This will use the mini 3D banner rather than the full width banners. 

## Hide 4K script
If you don't want to keep a separate 4k and non 4k library and instead have a single library with all your films. This script is for you. This will go through the library and search through your library for films that only have a 4K version available. From there it will add an untranscodable tag to them. If you add a non 4K version of the film at a later date the next time the hide-4k script runs, it will remove the untranscodable tag and the film will be viewable by your users. 

By restricting your users to Exclude films with the 'Untranscodable' tag, your users won't be able to see these films. So you won't be getting messages from your friends and family saying that their streams are buffereing as your server melts in the corner. 

![restrict users](https://i.imgur.com/Dv5uNxI.png)

## Enable the Transcode option for hide 4k films 
Now if your server can handle a 4k trancode, you can use this option to create an 'optimised' version of your film. This will send the film to plex so it can create a 1080p optimised version of the film. Then plex will serve that file to your remote users rather than the 4k version. This is useful if you server is powerful enough for one or two 4k transcodes but you want to limit them to happen overnight when your server isn't doing anything else. 

Once an optimized version has been created, the next time the hide-4k script runs, it will remove the untranscodable tag and your users will be able to stream the newly created version of your film. 

## Enable Disney Collection
This scans all your films for any mention of "Disney" in the studio. If there is a match it adds the film to the disney collection. 

## Enable Pixar Collection
As above but with Pixar. 