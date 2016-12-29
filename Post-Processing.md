Watcher supplies a method to post-process completed or failed downloads. Currently Watcher only supports NZBGet and Sabnzbd.

## Scripts

In `watcher/post scripts` you will find a python script with the name of your downloader. Copy this to the appropriate scripts directory for your downloader, and rename to watcher.py if you wish.

## NZBGet
Open NZBGet and set up a new category in Settings. The category name *must* match the category set up in Watcher's downloader settings.

![](http://i.imgur.com/gFhLbNz.png)

In the NZBGet sidebar, open Watcher. If the option is not there you may need to restart NZBGet. Add your Watcher server information. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the image.

![](http://i.imgur.com/CVkOr1Q.png)

Save your settings and restart NZBGet.

## Sabnzbd
Open the post-processing script in a text editor and modify the `conf` entry at the top of the file. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the example.

`conf = {`
    `'watcherapi': '12345678987654321',`
    `'watcheraddress': 'http://localhost:9090/watcher',`
    `'sabkey': 'SABAPIKEY',`
    `'sabhost': 'localhost',`
    `'sabport': '8080'`
`}`

Open Sabnzbd and set up a new category. The category name *must* match the category set up in Watcher's downloader settings.

![](http://i.imgur.com/3RoZeIz.png)

In Switches, un-check the option to Post-Process Only Verified Jobs.

![](http://i.imgur.com/7k70UPC.png)

Save your settings and restart Sabnzbd.

