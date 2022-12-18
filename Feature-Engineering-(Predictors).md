## Predictors

The Pitcher Statistics were calculated for the previous 5 games, meanwhile, all the other rolling statistics were calculated for the previous 50 days. The reasoning for this, I wanted to try `RANGE` as well as `ROWS` clause that is applied to window functions. 

Following predictors were created to predict if the home team wins:

### Pitcher Statistics
**NOTE: For all the Pitcher Statistics, only starting pitcher is considered** - `...where startingPitcher = 1`

***

Name: **H_rolling_strikeout**

Description: Rolling Strikeout calculated over last 5 games for the Home team. 

***

Name: **H_rolling_walk**

Description: Rolling Walk calculated over last 5 games for the Home team.

***

Name: **H_rolling_hits**

Description: Rolling Hits calculated over last 5 games for the Home team.

***

Name: **H_rolling_outs_played**

Description: Rolling Outs Played calculated over last 5 games for the Home team.

***

Name: **H_rolling_pitches_thrown**

Description: Rolling Pitches Thrown calculated over last 5 games for the Home team.

***

Name: **A_rolling_strikeout**

Description: Rolling Strikeout calculated over last 5 games for the Away team. 

***

Name: **A_rolling_walk**

Description: Rolling Walk calculated over last 5 games for the Away team.

***

Name: **A_rolling_hits**

Description: Rolling Hits calculated over last 5 games for the Away team.

***

Name: **A_rolling_outs_played**

Description: Rolling Outs Played calculated over last 5 games for the Away team.

***

Name: **A_rolling_pitches_thrown**

Description: Rolling Pitches Thrown calculated over last 5 games for the Away team.

***

### Batting Statistics

Name: **H_rolling_batting_avg**

Description: Rolling Batting Average calculated over last 50 days for the Home team.

***

Name: **H_total_bases**

Description: Rolling Total Bases calculated over last 50 days for the Home team. _Total Bases = Single + (2 x Double) + (3 x Triple) + (4 x Home Run)_

***

Name: **A_rolling_batting_avg**

Description: Rolling Batting Average calculated over last 50 days for the Away team.

***

Name: **A_total_bases**

Description: Rolling Total Bases calculated over last 50 days for the Away team. _Total Bases = Single + (2 x Double) + (3 x Triple) + (4 x Home Run)_

***

### Other Predictors

Name: **H_finalScore_SD**

Description: Rolling Average of the difference (a^2 - b^2) between final scoreline of Home team and Opponent team over last 50 days for the Home team. 

`avg(finalScore*finalScore - opponent_finalScore*opponent_finalScore) as H_finalScore_SD`

_Example: If the scoreline was 12 - 7. This predictor would do (12x12 - 7x7) as H_finalScore_SD_ 

***

Name: **A_finalScore_SD**

Description: Rolling Average of the difference (a^2 - b^2) between final scoreline of Away team and Opponent team over last 50 days for the Away team. 

`avg(finalScore*finalScore - opponent_finalScore*opponent_finalScore) as A_finalScore_SD`

_Example: If the scoreline was 12 - 7. This predictor would do (12x12 - 7x7) as A_finalScore_SD_ 

***

Name: **rolling_batting_avg_diff**

Description: Difference between the Home Batting Average and the Away Batting Average over last 50 days. 

`H_rolling_batting_avg - A_rolling_batting_avg AS rolling_batting_avg_diff`

***

Name: **total_bases_diff**

Description: Difference between the Home Total Bases and the Away Total Bases over last 50 days. _Total Bases = Single + (2 x Double) + (3 x Triple) + (4 x Home Run)_

`H_total_bases - A_total_bases AS total_bases_diff`

***

Name: **rolling_strikeout_diff**

Description: Difference between the Home Strikeout and the Away Strikeout over last 50 days. 

`H_rolling_strikeout - A_rolling_strikeout AS rolling_strikeout_diff`

***

Name: **rolling_hits_diff**

Description: Difference between the Home Hits and the Away Hits over last 50 days. 

`H_rolling_hits - A_rolling_hits AS rolling_hits_diff`

***        

Name: **rolling_walk_diff**

Description: Difference between the Home Walk and the Away Walk over last 50 days. 

`H_rolling_walk - A_rolling_walk AS rolling_walk_diff`

***       

Name: **rolling_outs_played_diff**

Description: Difference between the Home Outs Played and the Away Outs Played over last 50 days. 

`H_rolling_outs_played - A_rolling_outs_played AS rolling_outs_played_diff`

***         

Name: **rolling_pitches_thrown_diff**

Description: Difference between the Home Pitches Thrown and the Away Pitches Thrown over last 50 days. 

`H_pitches_thrown_played - A_pitches_thrown_played AS rolling_pitches_thrown_diff`

***         

Name: **H_best_streak**

Description: Finding the best steak for the Home team over last 50 days. `max(home_streak)` 

***         

Name: **A_best_streak**

Description: Finding the best steak for the Away team over last 50 days. `max(away_streak)` 

***         

Name: **H_current_streak**

Description: Finding the current steak for the Home team. `lag(home_streak)` 

***         

Name: **A_current_streak**

Description: Finding the current steak for the Away team. `lag(away_streak)` 

***         

Name: **temperature**

Description: Temperature on the matchday.

***         

