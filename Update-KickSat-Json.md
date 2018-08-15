The file below automatically compresses the kicksat board repo (KickSatBoards-ArduinoIDE), moves the zip file to the board manager repo

[JSON file](https://github.com/kicksat/BoardManager-ArduinoIDE/blob/master/IDE_BoardManager/updateKickSatJSON.sh)

(BoardManager-ArduinoIDE), and then updates the JSON file as the next version. The version number is defined as the next biggest

version number in the folder for the kicksat boards (e.g. if a file exists at 1.0, 1.1 is created). The user must define the major

revision number (see below). This file must be run from the folder: GitHub/BoardManager-ArduinoIDE/IDE_BoardManager/.

This script requires to command-line tool: jq

To install jq, run in terminal: sudo apt install jq

To run updateKickSatJSON.sh:

   Open terminal
   Navigate to "$HOME/Documents/GitHub/BoardManager-ArduinoIDE/IDE_BoardManager/"
   Type: chmod +x updateKickSatJSON.sh
   Type: . updateKickSatJSON.sh