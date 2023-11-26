# Personal reports

**Alan Parik:**
- Fixed critical issue related to performance where algorithm took too much RAM and ran out of memory on bigger datasets. Solution was to save intermediate results to .pkl file.
- Wrote separate methods for autonomous reading and saving to .pkl files with proper file naming.
- Made configuration of our ai-lab model so it can run faster using GPU computation powers and not CPU.
- Built Gradient Boosting classification model and tested it on ~3000 images.

Time spent: ~21h


**Paula Pakina:**
- Wrote a function to calculate mean, standard deviation and percentile 25/75.
- Implemented a Logistic Regression model and tested it on ~3000 images.
- Implemented k-Nearest Neighbors model and tested it on ~3000 images.
- Fixed a bug when the code ignored pictures where Hs_class = 0.
- Wrote a method that generates a dataset with an equal number of images in each class.

Time spent: ~20h


**Ilja Lastovko:**
- Wrote a function to find the confusion matrix, from which we can look at the true and predicted values and compare them.
- Added a method for calculating such model values as recall, precision, f1-score and support.
- Added tensorboard method to display accuracy and loss graphs.
- Built Random Forest classification model and tested it on ~3000 images.
- Changed the format for storing and using all data to pandas, due to some errors when using numpy array.

Time spent: ~20h


# Next sprint plan
- Analyze and compare results of multiple classification models (Logistic Regression, k-Nearest Neighbors, Random Forest, Gradient Boosting) and find out which model shows better accuracy.
- Train same models on different datasets (32px, 128px, 256px, 512px).
- Find out why all models cannot properly predict classes 2 and 4.