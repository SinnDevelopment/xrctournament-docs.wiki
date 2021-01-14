# Usage

The first time that xRCTournament is run in a new directory, it'll create a `config.json` file that handles the configuration of the program.

The default configuration is provided here:
```
{
  "competitionName": "xRC Tournament",
  "enableWebserver": true,
  "fileReadSpeed": 5,
  "matchDataDir": "./",
  "matchConfig": {
    "logfileDirectory": "./",
    "playoffSchedule": "elimschedule.csv",
    "playoffsEnabled": true,
    "qualSchedule": "schedule.csv",
    "qualificationsEnabled": true
  },
  "twitchChannel": "SinnDevelopment",
  "webserverPort": 8080,
  "websiteUrl": "localhost"
}
```

To get up and running quickly, disable the `qualificationsEnabled` setting, and set the `matchDataDir` setting to the full path to the folder that has the xRC Simulator match files (this is set either in the game window, or as a server parameter).

## Twitch Embed Setup

To properly have the Twitch embed work, you'll need to update the `websiteUrl` parameter to the domain (without port, or http/s) that the server will be accessed from. If this is just a local copy, localhost is fine. Last is to change the `twitchChannel` value to the desired channel to embed.

