## Models

* The test-train split was formulated by considering `game_id` > 12930 as test, and `game_id` <= 12930 as train.

* **Random Forest Model:** Accuracy - 51.43
* **K-nearest Neighbors:** Accuracy - 51.58
* **Neural Network:** Accuracy - 50.43

* The other two Models that I built but removed later were **Logistic Regression** and **Support Vector Machine**, both yielded accuracy of about 49%.

## Future Work
* Remove predictors which are highly correlated.
* Create more and more features and maybe we could get accuracy closer to 60%. 