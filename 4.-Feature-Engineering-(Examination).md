## Feature Importance

* Although all the values for random forest feature importance are quite low, it was really nice to see the two features that I created (**H_finalScore_SD** and **A_finalScore_SD**) came out at the top.  
<img width="850" alt="Screen Shot 2022-12-18 at 9 51 26 AM" src="https://user-images.githubusercontent.com/89816387/208281363-736156cd-45d5-42e3-b694-82559e246ee9.png">

## p-value

The predictors with one of the lowest p-value:

* H_batting_average (9.159576e-10)
* H_total_bases (1.617769e-09)
* H_rolling_outs_played (4.100483e-09)

## Correlation (Pearson's R)

* Highly Correlated predictor pairs: **H_rolling_pitches_thrown** and **A_rolling_pitches_thrown** 
* Predictor pairs with low correlation: **H_rolling_pitches_thrown** and **temperature**

## Brute Force Results

* The predictors with highest weigthed mean of response were **A_rolling_hits** and **H_rolling_pitches_thrown**


