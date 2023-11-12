# Personal reports

**Alan Parik:**
- Separated code of the CNN model and utils functions, put CNN into separate class and modified it so it can be run and controlled directly from ai-lab linux terminal.
- Made initial ai-lab project setup (wrote bash .sh script and model exe file) so the CNN model can be trained and tested using computational power of ai-lab cluster.
- Wrote additional methods for CNN model class to get easier control of entire model while training it by specifying execution parameters directly in exe file.
- Added logging to all methods for better code execution overview.

Time spent: ~20h


**Paula Pakina:**
- Added a function that determines the size of a tif file and thereby filters out broken or incomplete files.
- Added a function that plots accuracy and loss graphs, to monitor and analyze the performance of the model.
- Optimized the code

Time spent: ~18h


**Ilja Lastovko:**
- Divided the Hs value (wave height) into 6 different classes, where class 0 is 0-0.5m, class 1 is 0.51-1m, class 2 is 1.01-1.5m, class 3 is 1.51-2m, class 4 is 2.01-2.5m, class 5 is 2.51+m.
- Changed the model so that it predicts the class and not the exact Hs value. 
- Added a function that predicts a class if you insert a tif file into it, based on a trained model. 

Time spent: ~20h

**Together:**
- Tested different versions of CNN models.
- Fixed various bugs with the sizes of pictures and squares that arose when training the model.
- Encountered an error of insufficient RAM in the free version of Google Colab, after which we decided to run the code in TalTech ai-lab.
- Tested the code in ai-lab on 900+ tif files.

# Next sprint plan
- Optimize .tif image reader method since it is using toooo much RAM currently.
- Fix bug when model stops reading .tif images at some random point.
- Test CNN models with different layers structure and see which model can produce better predicting accuracy.