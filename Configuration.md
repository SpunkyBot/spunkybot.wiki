#### Modify your Urban Terror Server config file
* `seta g_logsync "1"`
* `seta g_loghits "1"`

#### Modify the Spunky Bot settings
* Open the file `/conf/settings.conf`
* Change the IP address, port and RCON Password according to your environment
    * `server_ip` IP address of the game server, `127.0.0.1` is recommended
    * `server_port` Port of the game server, `27960` is the default port for Urban Terror
    * `rcon_password` Password for RCON access
    * `log_file` Full path of the `games.log` log file of the game server
    * `show_rules` Enable or disable displaying the content of the rules.conf file
    * `rules_frequency` Interval when the rules shall be repeated
    * `max_ping` Maximum allowed ping, player with higher ping will receive a warning and will be kicked
    * `task_frequency` Interval when player ping, spectator on full server and player warnings shall be checked
    * `teamkill_autokick` Enable or disable the autokick function for team killing
    * `verbose` Enable or disable debug messages
    * `iamgod` Enable or disable the option the get Head Admin
* Modify the paths to the `games.log` log file and the `rules.conf` file
* Start the Bot: `python spunky.py`

#### First start instruction
* Set in the config file `/conf/settings.conf` the value `iamgod=1`
* Start the Bot, connect to your game server and enter in the global chat `!iamgod`. This will give you the admin level "Head Admin"
* Afterwards set the value `iamgod=0` and restart the Bot (important step!)

#### Advanced configuration
* Use [Supervisor](http://supervisord.org) to run Python scripts as a daemon