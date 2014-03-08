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
    * `show_rules` Enable (1) or disable (0) displaying the content of the rules.conf file
    * `rules_frequency` Interval in seconds when the rules/advertisements shall be repeated
    * `max_ping` Maximum allowed ping, player with higher ping will receive a warning and will be kicked. Set to 0 to disable this feature
    * `task_frequency` Interval in seconds when player ping, spectator on full server and player warnings shall be checked
    * `teamkill_autokick` Enable (1) or disable (0) the autokick function for team killing
    * `kick_spec_full_server` Warn and kick spectators when more than X players are connected to the server. Set to 0 to disable this feature
    * `verbose` Enable (1) or disable (0) debug messages
* Start the Bot manually: `python spunky.py`

#### First start instruction
* Connect to your game server and type `!iamgod` in global chat to get the admin level "Head Admin". This command is only once available.

#### Advanced configuration
* Use the provided initscript to run Spunky Bot as a daemon.