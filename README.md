# SMHS Young Knights Frosh stats

Interactive season dashboard for the Young Knights freshman basketball team.

- **Team:** record, scoring, the four factors, and per-game comparison with opponents
- **Games:** trends by game, results, and a box score for any game
- **Players:** sortable season stats, shot volume vs. efficiency, and game-by-game numbers for each player

Stats come from the GameChanger box score for each game. Each season has its own folder in `data/` (`fall-2026`, `winter-2026-27`), and the season picker at the top switches between them (`?season=fall-2026` links straight to one). The newest season opens by default.

- `data/<season>/games.csv`: one row per game, with both teams' totals
- `data/<season>/game_log.csv`: one row per player per game

To add a game, append its rows to both files for that season. To start a new season, add a folder with the two header rows and add it to the top of `SEASONS` in `assets/runtime.js`.
