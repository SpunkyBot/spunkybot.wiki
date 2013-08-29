#### Modify your Urban Terror Server config file
* `seta g_logsync "1"`
* `seta g_loghits "1"`

#### Modify the Spunky Bot settings
* Open the file `/conf/settings.conf`
* Change if needed the IP address, port and RCON password
* Modify the paths to the `games.log` log file and the `rules.conf` file
* Start the Bot: `python spunky.py`

#### First start instruction
* Set in the config file `/conf/settings.conf` the value `iamgod=1`
* Start the Bot, connect to your game server and enter in the global chat `!iamgod`. This will give you the admin level "Admin Head"
* Afterwards set the value `iamgod=0` and restart the Bot (important step!)

#### Advanced configuration
* Use [Supervisor](http://supervisord.org) to run the Python script as a daemon