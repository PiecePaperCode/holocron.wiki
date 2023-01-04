# Holocron Software Manual

Welcome to the manual for the Holocron software, a tool for organizing and running Swiss-style tournaments. This manual will cover the various features and functionality of the software, including how to add and remove players, generate pairings, and view rankings.

## Players Tab

The Players tab allows you to add and remove players from the tournament. To add a player, simply enter their name and click the "Add Player" button. You can also remove a player by clicking the "Remove" button next to their name.

![Players tab screenshot](https://github.com/PiecePaperCode/holocron/blob/main/img/players.png?raw=true){:width="200"}

## Tournaments Tab

The Tournaments tab is where you can generate and view the pairings for each round of the tournament. To generate pairings, click the "Generate Pairings" button. The software will use the Swiss pairing system to match players with the same number of event points, while also avoiding rematches and giving byes to the lowest-ranked players who have not yet received a bye.

![Tournaments tab screenshot](https://github.com/PiecePaperCode/holocron/blob/main/img/tournament.png?raw=true){:width="200"}

## Ranking Tab

The Ranking tab displays the current rankings for all players in the tournament. The rankings are determined by the number of event points each player has earned.

![Ranking tab screenshot](https://github.com/PiecePaperCode/holocron/blob/main/img/ranking.png?raw=true){:width="200"}

## Additional Notes

- Players can be added and removed dynamically during the tournament, and the pairings will be updated accordingly.
- The pairing algorithm sets the bye to the lowest scoring player who has not yet received a bye.
- The pairings are performed three players at a time, starting with the top ranked player and working down to the lowest ranked player.
- The software will not pair players twice in a single tournament.
- If all pairings have been exhausted, no additional rounds will be generated.
