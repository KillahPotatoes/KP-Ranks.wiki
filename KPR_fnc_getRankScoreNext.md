### Description
Gets the needed score for the next rank of the current player.

### Parameter(s)
* 0: STRING - Steam UID of the player (default: uid of current player)

### Returns
* NUMBER

### Example
```sqf
// Show the executing player, which score he needs to keep his current rank
hint format ["You need a score of %1 to be promoted to the next rank.", [] call KPR_fnc_getRankScoreNext];
```