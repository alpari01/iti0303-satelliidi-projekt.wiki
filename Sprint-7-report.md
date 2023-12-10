# Personal reports

**Alan Parik:**
- Added the model_fit_multiple method, which loads all databases with different squares at once into one large data set with 6k .tif files, 1000 in each class, 1200 of each square size (32px-512px).
- Fixed a bug when all models did not predict values for classes 2 and 4.
- Analyzed and compared the results of 4 different classification models (logistic regression, k-nearest neighbors, random forest, gradient boosting) on every type of dataset and found out that Random Forest showed the best accuracy.
- Created documentation of proper usage of model builder, dataset builder and model fitter methods.

Time spent: ~21h


**Paula Pakina:**
- Added functions for creating a matplotlib picture of a large .tif file.
- Added logic in which the algorithm loops through all indexes and draws the predicted Hs class in the right place. 
- A color is also added, where class 0 is green, …, class 5 is red, so that the height of the waves can be clearly seen in the final matplotlib picture.

Time spent: ~19h


**Ilja Lastovko:**
- Added an additional function to the algorithm for finding indices, which takes the required square using these indices from a large .tif file.
- Added an additional function to the algorithm for finding indexes, which calculates the metrics for this square.
- Made a logic in which a model is created, trained, then predicts Hs class for each metrics and saves everything in a dict in the format {indices1: hs_class1, indices2: hs_class2, …}.

Time spent: ~23h

![Screenshot 2023-12-09 at 14 03 01](https://github.com/alpari01/iti0303-satelliidi-projekt/assets/92253748/9bf9fef4-d224-48bd-b74d-41cb06542a60)

# Next sprint plan
- Project documentation: README.md, project description, installation, launch, examples of use.
- Finding and fixing bugs.
- Code optimization.

