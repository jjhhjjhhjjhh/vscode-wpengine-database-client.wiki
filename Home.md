# How to connect to WPEngine database without this extension
[Create SSH keys and set up SSH keys in WPEngine](https://wpengine.com/support/ssh-gateway/#Add_SSH_Key).

Open a terminal and run `ssh -tL 3307:localhost:3306 SITE_NAME@SITE_NAME.ssh.wpengine.net 'grep -o -P \".{0,2}WPENGINE_SESSION_DB_PASSWORD.{0,25}\" ./sites/SITE_NAME/_wpeprivate/config.json; bash -l'` where `SITE_NAME` is the name of your environment/site. This will forward all connections to your 3307 port through ssh to your site's database connection on it's localhost. As long as terminal is running that connection, anything sent to localhost:3307 will hit wpengine's localhost:3306. [More info](https://wpengine.com/support/setting-remote-database-access/)

Open your db connection program (this repo is forked from such an extension) and connect it to localhost:3307 using the following credentials:
* **Connection Method**: Standard (TCP/IP)
* **Hostname**: 127.0.0.1
* **Port**: 3307
* **Username**: Environment Name (e.g. testinstall)
* **Password**: Database Password (returned by terminal as `,'WPENGINE_SESSION_DB_PASSWORD':'THIS_IS_THE_PASSWORD',` after using the command in the previous step)
* **Default Database/Schema**: wp_ + Environment Name (e.g. wp_testinstall)

# How to connect to WPEngine database with this extension (functionality not present currently)
Set up connection details, including Environment Name and Database Password, in connection wizard

Once connection is made, import/export buttons will be available, which will run port forwarding long enough to execute import/export.
