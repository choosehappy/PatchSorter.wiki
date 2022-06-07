To be able to use PS to it's best and obtain a good labeled output, we share some best practices labelling digital pathology data. 

##### 1. Train DL first
Once the user has uploaded images and completed making patches, user will navigate to View Embed Page.
Until this point there is not trained model and hence user should train the deep learning model first, this will be a unsupervised training.
Training module in PS tool can be configured, details on this is available in [Train DL](https://github.com/choosehappy/PatchSorter/wiki/Hyper-Parameter) section on Hyper-Parameter page.

The initial training epocs will be defined by the user or defaults to 100, system will actively check the progress and at any point if loss drops below the defined minimum_loss defined for early stop, the training will converge.

##### 2. Embed Patches
After the model is been trained , user would Embed Patches in 2D space and clusters would be formed based on the number of classes defined in the project.
And a plot will be displayed to the user, at this points user should click on [Show Patches](https://github.com/choosehappy/PatchSorter/wiki/View-Embed-Page#2show-patches) and view how the patches are distributed over the plot.




