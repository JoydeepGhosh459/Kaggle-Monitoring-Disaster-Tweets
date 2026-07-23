## Kaggle - Monitoring Disaster Tweets

## Project Purpose:

Twitter has become an important communication channel in times of emergency, so agencies are now interested in programmatically monitoring Twitter.

## Dataset:

1. The dataset contains 10000 tweets that were hand classified.
2. There are 7613 rows and 5 columns in train dataset, and 3263 rows and 4 columns in test dataset.
3. Number of missing data for column keyword: 61(train), Number of missing data for column location: 2533(train).

## Goal:

1. The aim is to build a machine learning model that predicts which Tweets are about real disasters and which one’s aren’t.
2. Disaster relief organizations and news agencies will monitor tweets as people announce an emergency they observe in real-time.

## Results and Model Evaluation:

### Exploratory Data Analysis:

1. **Barplot**
* plotting target value counts i.e. 0 and 1 in training set.
2. **Heatmap**
* plotting missing data for each column in training set.
3. **Histogram**
* plotting disaster and not disaster tweets distributed across characters in tweets.
4. **Distplot**
* plotting disaster and not disaster tweets distributed across average word length in each tweet.
5. **Distplot(axvline)**
* Word count histogram - 25th percentile:  11.0, 50th percentile(mean):  15.0, 75th percentile:  19.0.

### Predictive Models:

1. **Sequential(SpatialDropout1D, LSTM(64, dropout=0.2, recurrent\_dropout=0.2)) :**  (Precision: 79%, Accuracy: 79%, Recall: 87%, F1 Score: 83%)
2. **Sequential(SpatialDropout1D, LSTM(128, dropout=0.2, recurrent\_dropout=0.2)) :** (Precision: 80%, Accuracy: 80%, Recall: 86%, F1 Score: 83%)
3. **Sequential(Conv1D, LSTM(64, dropout=0.2, recurrent\_dropout=0.2)) :** (Precision: 78%, Accuracy: 79%, Recall: 88%, F1 Score: 83%)

### Sequential(SpatialDropout1D, LSTM(128, dropout=0.2, recurrent\_dropout=0.2)) :

1. **Precision:** Precision is \~80%, which means that we don't have a large amount of False Positives.
2. **Accuracy:** Accuracy is \~80% which means that the model correctly predicts 4/5 of the tweets.
3. **Recall:** Recall is 86% which means that the model accurately predicts most True Positives.
4. **F1 Score:** The F1 score is \~83%, which is great since it takes into account both False Positives and False Negatives.

### Next Steps: Monitor performance and retrain predictive models with more data as more data becomes available.

### In Repository:

1. Data Dictionary
2. Jupyter Notebooks
-Twitter Data - Recurrent Neural Network.ipynb

