### Description
Gets the needed score to keep the current player rank.

### Parameter(s)
* 0: STRING - Steam UID of the player (default: uid of current player)

### Returns
* NUMBER

### Example
```sqf
// Show the executing player, which score he needs to keep his current rank
hint format ["You need to stay above a score of %1 to keep your current rank.", [] call KPR_fnc_getRankScore];
```