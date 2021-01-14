# Schedule

xRC Tournament uses a modified version of the schedule generated from MatchMaker by IdleLoop software, in a CSV format.

The format is the same for qualification and playoff matches.

This is an example schedule:
```
0,1598462799,Red1,Red2,Red3,Blue1,Blue2,Blue3
1,1598462799,Team1,Team2,Team3,Team4,Team5,Team6
2,1598462799,Team2,Team3,Team5,Team4,Team6,Team7

...

```
The columns are as follows:

* Match number, zero indexed.
* Match start time, in unix epoch timestamp format.
* Red 1 player name
* Red 2 player name
* Red 3 player name
* Blue 1 player name
* Blue 2 player name
* Blue 3 player name