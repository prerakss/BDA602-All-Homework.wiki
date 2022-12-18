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

        "H_rolling_batting_avg",
        "H_total_bases",
        "A_rolling_batting_avg",
        "A_total_bases",
        "H_finalScore_SD",
        "A_finalScore_SD",
        "rolling_batting_avg_SD",
        "total_bases_SD",
        "rolling_strikeout_SD",
        "rolling_hits_SD",
        "rolling_walk_SD",
        "rolling_outs_played_SD",
        "rolling_pitches_thrown_SD",
        "H_best_streak",
        "A_best_streak",
        "H_current_streak",
        "A_current_streak",
        "temperature"
