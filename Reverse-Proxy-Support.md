Watcher can be served behind a reverse proxy such as Nginx or Apache. A few things must be adjusted to enable this.

#### Watcher
* Open your config file config.cfg and find the "Server" block
* Change the line that says "customwebroot": false, to "customwebroot": true,
* If you wish to use a different path than /watcher, change "customwebrootpath": "/watcher",  to         "customwebrootpath": "/mypath", 

It is always wise, when exposing an application to the internet, to secure it. You can enable user/password verification in Settings > Server.

After this your webui will be available at `address/watcher`

#### Post-Processing
* Open your Watcher post-processing script
* Change the Watcher address/port to `http://address:port/watcher`


#### Nginx
Copy the following to your Nginx config.


    location ~ ^/**location** {

        proxy_pass http://**ADDRESS**:**PORT**;

        proxy_pass_header  Set-Cookie;

        proxy_pass_header  P3P;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    }


Change \*location\*, \*ADDRESS\*, and \*PORT\* to the correct webroot, address, and port for your watcher server.