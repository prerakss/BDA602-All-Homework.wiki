## Database
* baseball.sql database is used, contains baseball statistics from 2007 to 2012.
* MariaDB.


* For this project, following tables were used to build predictors:
> * game
> * boxscore
> * pitcher_counts
> * team_batting_counts
> * boxscore
> * team_streak

* The response variable is obtained from the `boxscore` table - `case when winner_home_or_away = 'H' then 1 else 0 end as 'HomeTeamWins'`

* A final baseball features table was built which was indexed on `game_id`.