## Compatible

- CMD (Windows, default)
  - `"openInTerminal": true`
  - `"terminalStartCommand": "cmd /c start"`

- Gnome Terminal (Linux)
  - `"openInTerminal": true`
  - `"terminalStartCommand": "gnome terminal --"`

- SSH with `screen`
  - `"restartScriptPath": "./start.sh"`
  - `"openInTerminal": false`
  - Modify the start script to incorporate `screen-dm` and `; exit` to run a command via screen, and close the screen when the process exits
  - `./start.sh`:
    ```
    #!/usr/bin/env bash
    screen -dm java -Xmx2G -jar fabric-server-launch.jar nogui; exit
    ```
