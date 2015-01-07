[» Home](./) / Installation / Configuration

#### Modify your Urban Terror Server config file
Open your server config file: `sudo vi /opt/urbanterror/.q3a/q3ut4/server.cfg`

Modify the following parameter:
* `seta g_logsync "1"`
* `seta g_loghits "1"`

Restart the Urban Terror server.

#### Modify the Spunky Bot settings
* Open the file `/conf/settings.conf`
* Change the IP address, port and RCON Password according to your environment
    * `server_ip` IP address of the game server, `127.0.0.1` is recommended
    * `server_port` Port of the game server, `27960` is the default port for Urban Terror
    * `rcon_password` Password for RCON access
    * `log_file` Full path of the `games.log` log file of the game server
    * `show_rules` Enable (1) or disable (0) displaying the content of the rules.conf file
    * `rules_frequency` Interval in seconds for repeating the rules/advertisements
    * `task_frequency` Interval in seconds when player ping, spectator on full server and player warnings shall be checked. Set to 0 to disable this feature
    * `max_ping` Maximum allowed ping, player with higher ping will receive a warning and will be kicked. Set to 0 to disable this feature
    * `kick_spec_full_server` Warn and kick spectators when more than X players are connected. Set to 0 to disable this feature
    * `teamkill_autokick` Enable (1) or disable (0) the autokick function for team killing
    * `show_country_on_connect` Enable (1) or disable (0) displaying the message "Player connected from..."
    * `show_first_kill` Enable (1) or disable (0) displaying the message "firstblood" / "first nade kill"
    * `show_hit_stats_respawn` Enable (1) or disable (0) displaying hit statistics during respawn
    * `autobalancer` Enable (1) or disable (0) autobalancing of teams at the end of the round/match
    * `allow_teams_round_end` Enable (1) or disable (0) allowing command !teams only at end of the round/match
    * `verbose` Enable (1) or disable (0) debug messages
    * `support_lowgravity` Enable (1) or disable (0) support for Low Gravity Server
    * `gravity` Set the parameter `g_gravity` to the given value, default: 800

* Start the Bot manually: `python spunky.py`


#### First start instruction
* Connect to your game server and type `!iamgod` in global chat to get the admin level "Head Admin". This command is only once available.


#### Advanced configuration
Use the provided initscript to run Spunky Bot as a daemon:

__Installation:__
- Modify the lines 20-22 of the file __debian_startscript__ to suit where you installed Spunky Bot, and which user is running the Urban Terror server
- Move the file to /etc/init.d/spunkybot: `sudo mv debian_startscript /etc/init.d/spunkybot`
- Make it executable: `sudo chmod +x /etc/init.d/spunkybot`
- Start the Bot at server boot: `sudo update-rc.d spunkybot defaults`
- Manual start of the Bot: `sudo /etc/init.d/spunkybot start`