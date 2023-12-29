blog: https://kyj0105.tistory.com/65

# Dataset
1. ufc-master.csv
https://www.kaggle.com/datasets/mdabbert/ultimate-ufc-dataset
2. raw_fighter_detail.csv
https://www.kaggle.com/datasets/rajeevw/ufcdata

# Data preprocessing
1. changing date
2. delete unnecessary feature
> 1) current streak
> 2) gender
3. class mapping
> 1) player's name
> 2) stance, title_bout, Winner, rank
> 3) delete NULL, NAN
4. add player data
5. split data(train, validation, test)
6. weight, height, reach mapping

# Machine learning model
1. regression: player's odds
> 1) underfitting or overfitting
> 2) select data
2. classification: winner
3. regression: with winner data> 
> 1) train data
> 2) test data

# Conclusion
It seems difficult to predict the odds only with the ufc data.
There is no direct correlation between the winner and the odds.
To predict odds, more features(such as the player's salary, the number of paid people, etc.) will be needed.