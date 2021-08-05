# Manual Installation
## Requirements:
* Python 3.6
* pip
* ffmpeg
* git

You will also need read/write access to your Plex media directories in order to create the backup posters. Backup posters are strongly recommended. 

### Installation on Linux
Make sure you have Python and ffmpeg installed on your machine. 

Clone the repo onto your machine
`git clone https://github.com/jkirkcaldy/plex-utills.git`

Enter the directory
`cd plex-utills`

Install the python requirements
`pip3 install -r requirements.txt`

### Installation on Windows
Make sure you have Python and ffmpeg installed on your machine. 

Clone the repository onto your machine or download the zip from [Plex-Utills Repo](https://github.com/jkirkcaldy/plex-utills)

Open the folder and somewhere inside the folder window hold the shift key and right click. On the right click menu select open command prompt here.

In the command prompt type `pip3 install -r requirements.txt`


***


From here the instructions for all operating systems are the same. 

***

Edit the config file.
`nano config/config.ini`

You must change the Plex URL to match your plex server. This should be an IP address and port like this example:
`PLEX_URL = http://192.168.0.100:32400`

You must enter your Plex token. To find your plex token, open Plex in a web browser, click on the three dots on the bottom left of any media on your server. Then select 'Get Info' at the bottom of the menu. 

From there Click view XML at the bottom of the pop-up. 

This will bring up a webpage where you can see all the metadata about the file. You can ignore all of that. your token will be the very last part of the URL and will appear as: `PLEX_TOKEN=somerandomsrting` You just need the string of letters and numbers. 

Enter this token in the config taking care to remove the `<>` from the temporary data. 

You will likely need to change the Plex path and the mounted path to match your set up. If you know what these are then you can fill them out. If you aren't sure make sure the config file is saved and you can run the setup helper to help fill out this data. 

`PLEXPATH` is the path that Plex sees for your media. In the Plex Inc. Docker container this is `/data`, for the binhex_plex docker containers it is `/media` Your path may vary, the setup helper will tell you what path Plex is using. 

`MOUNTEDPATH` is the path that you have mounted your Plex media on the local machine running the script. 

To run the setup helper, make sure you are in the plex-utills directory and enter `python3 setup_helper.py`

This will give you an output similar to the following:

```
This file will help you locate the media path that Plex sees.
Running this will output a file location from your film library set in the config.ini
It will only work properly if you have used the correct plex naming protocols.
 Searching... 
Plex mount path for your movies is:
/media/Movies
 # You should use the mount path of all your media not just your movies folder. 
 checking poster download permissions... 
You're good to go
 Checking MOUNTEDPATH permissions... 
Oops, it looks like  " /films "  isn't correct or doesn't have the right permissions
```

You should use the file path for the root of all your plex media. For example if you have a directory `/mnt/plex-media` that contains a `movies`, `TV Shows`, `4k Movies` directories, you should use `/mnt/plex` not `/mnt/plex/movies`. The same goes for your Plex path. Use the root directory of your media not the movies directory. 

Once you have made your changes to the config file, it is a good idea to run the setup_helper script again to make sure you see the expected result. 