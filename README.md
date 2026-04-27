# Intro
This project uses scikit-learn to create and applies models on the included datasets. The three models are:
* KNN
* Logistic Regression
* MLP Classifier

# Workflow
Each dataset is first preprocessed before fitting onto the model. Each model is fit using cross-validation as a baseline.
The models are then improved on using RandomSearchCV.
Once the models have been tuned, they are then compared to each other to see how they performed across the three datasets.




# Datasets
* [SMS Spam Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
* [Student Academic Performance Dataset](https://www.kaggle.com/datasets/mubashirsidiki/student-academic-performance-500-students)
 * [Mobile Price Classification](https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification)
