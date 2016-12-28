Watcher can be served behind a reverse proxy such as Nginx or Apache. A few things must be adjusted to enable this.

#### Watcher
* Open your config file and find the section `[Proxy]`
* Change the line that says `behindproxy = false` to `behindproxy = true`
* If you wish to use a different path than /watcher, change `webroot = /watcher` to `webroot = /my_path`

It is always wise, when exposing an application to the internet, to secure it. You can enable user/password verification in Settings > Server.

After this your webui will be available at `address:port/watcher`

#### Post-Processing
* Open your Watcher post-processing script
* Change the Watcher address/port to `http://address:port/watcher`


#### Nginx
Copy the following to your Nginx config.


    location **/location** {

        proxy_pass http://**ADDRESS**:**PORT**;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    }


Change \**location\**, \**ADDRESS\**, and \**PORT\** to the correct webroot, address, and port for your watcher server.