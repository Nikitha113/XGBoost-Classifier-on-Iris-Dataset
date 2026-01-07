# XGBoost-Classifier-on-Iris-Dataset
This project demonstrates the use of XGBoost Classifier to classify the Iris flower dataset. The workflow includes training the model, making predictions, converting numeric predictions into readable flower names, and evaluating model performance

Key Steps:
Load the Iris dataset from scikit-learn.
Split data into training (80%) and testing (20%) sets.
Initialize the XGBClassifier with custom parameters: n_estimators=300, learning_rate=0.1, max_depth=2.
Train the model using the training data.
Predict the flower species on the test set.
Convert predicted numeric labels to species names.
Compare actual vs predicted species and calculate accuracy.
Test predictions on new sample data.

Results:
High accuracy achieved (typically >95% on test set).
Model correctly predicts species for new unseen flowers.
Technologies Used:
Python
scikit-learn

XGBoost
NumPy / Pandas

#MachineLearning #XGBoost #Python #DataScience #Classification #AI #IrisDataset
