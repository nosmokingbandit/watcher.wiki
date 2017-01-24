Watcher supplies a method to post-process completed or failed downloads. Currently Watcher only supports NZBGet and Sabnzbd.

## Scripts

In `watcher/post scripts` you will find a python script with the name of your downloader. Copy this to the appropriate scripts directory for your downloader, and rename to watcher.py if you wish.

Depending on your operating system and environment you may need to change the permissions on the script to allow execution.

## NZBGet
Open NZBGet and set up a new category in Settings. The category name *must* match the category set up in Watcher's downloader settings.

![](http://i.imgur.com/gFhLbNz.png)

In the NZBGet sidebar, open Watcher. If the option is not there you may need to restart NZBGet. Add your Watcher server information. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the image.

![](http://i.imgur.com/CVkOr1Q.png)

Save your settings and restart NZBGet.

## Sabnzbd
Open the post-processing script in a text editor and modify the `conf` entry at the top of the file. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the example.
```
conf = {
    'watcherapi': '12345678987654321',
    'watcheraddress': 'http://localhost:9090/watcher',
    'sabkey': 'SABAPIKEY',
    'sabhost': 'localhost',
    'sabport': '8080'
}
```
Open Sabnzbd and set up a new category. The category name *must* match the category set up in Watcher's downloader settings.

![](http://i.imgur.com/3RoZeIz.png)

In Switches, un-check the option to Post-Process Only Verified Jobs.

![](http://i.imgur.com/7k70UPC.png)

Save your settings and restart Sabnzbd.

## Deluge

Open the post-processing script in a text editor and modify the config section at the top of the file. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the example.

The `category` *must* match the category in Settings > Downloader.

```
watcherapi = '12345678987654321'
watcheraddress = 'http://localhost:9090/watcher'
category = 'Watcher'
```

Open Deluge and open `Edit > Preferences`. Click on `Plugins` and enable the plugin `Execute`.
Click on `Execute` and add a new even `Torrent Complete`. Enter the path to the post-processing script and click `Add`.

![](http://i.imgur.com/qtqOOXH.png)

Apply the changes and restart Deluge.

## Transmission
Open the post-processing script in a text editor and modify the config section at the top of the file. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the example.

The `category` *must* match the category in Settings > Downloader.

```
watcherapi = '12345678987654321'
watcheraddress = 'http://localhost:9090/watcher'
category = 'Watcher'
```

Close Transmission and edit Transmission's `settings.json` file. This can be found in `~/.config/transmission/settings.json`.

Change the following two lines:

```
    "script-torrent-done-enabled": true,
    "script-torrent-done-filename": "/path/to/script/transmission.py",
```

Save your changes and start Transmission.

## QBittorrent

Open the post-processing script in a text editor and modify the config section at the top of the file. If you are running Watcher behind a proxy such as Apache or Nginx you must use the full path to watcher, as shown in the example.

The `category` *must* match the category in Settings > Downloader.

```
watcherapi = '12345678987654321'
watcheraddress = 'http://localhost:9090/watcher'
category = 'Watcher'
```

Open QBittorrent and open `Tools > Options`. Click on `Downloads` and scroll to the bottom. Enable `Run external program on torrent completion` and enter the path to the post-processing script followed by `"%N" "%D" "%R" "%I"`.
It my be necessary to preface the script path with `python` depending on your environment.

![](http://i.imgur.com/go6mPo7.png)

Apply settings and restart QBittorrent.