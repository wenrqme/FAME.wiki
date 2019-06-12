## Data preparation:
* Training dataset from UTK, all labeled by age, gender, & ethnicity (we took a subset of ages 18-50, consisting of 14000+ images)
* Dlib landmarks used (face_landmark_detection.py)
  * Normalize landmarks using the nose as center (x_31, y_31) and eye distance for size (x_43 – x_40) (scale_landmarks.py)

## FAME model training:
* Sample 1100 images from UTKFace (1000 train, 100 test)
* Use ALL landmark features for training
* 10 iterations:
  * Train with 10-fold cross-validation
    * Split train to have a train and dev set (train_size = 0.5)
    * Use the dev set to find best alpha based on lowest MSE
  * Look at performance on the test set
* Save coefficients and intercept of the model with the lowest MSE
* We look at the overall performance of the saved FAME model on the 100 test after training

## Logistic Regression model training
* Use all 14000+ images, removing the 100 images that were used as testing for FAME model training
* Use ALL landmark features for training
* 100 iterations:
  * Split data to a train, dev, and test set
  * Use dev set to find the best C
  * Look at performance with test set
* Save coefficients & intercepts of the model with highest accuracy
