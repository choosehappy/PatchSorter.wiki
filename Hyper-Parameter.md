### Hyper-Parameter Explanation 
PS is shipped mostly fully configured and the few *hyper-parameters* of interest are easily modifiable via 
the configuration file. 
These hyper-parameters can be modified in the *config.ini* file.
- [common]
- [flask]
- [train_dl]
- [make_embed]
- [show_patches]

---
When labelling different cells/object types, user needs to adjust the patchsize to be able to view the object correctly while assigning a label.
- *patchsize*: The *patchsize* is hyper-parameter in *[common]*. Currently the tool supports patch of size 32, 64 and 256 px. 
Example - cells like lymphocytes could do with a patchsize of 32 px, but for objects like a Glomeruli a patchsize of 256 px would be appropriate.

PS tool comes with 3 types of approaches AutoEncoder, Barlow Twins, SimCLR.  
- *train_script_name*: *train_script_name* hyper-parameter in *[train_dl]* can be assigned the approach suited for your project.
- *embed_script_name*: *embed_script_name* hyper-parameter in *[embed]* should be assigned the same approach used for Train.  

Eg:  
*train_script_name = ./approaches/simclr/train_dl_simclr.py*  
*embed_script_name = ./approaches/simclr/make_embed_simclr.py*

- *numepochs_inital*: The *numepochs_inital* hyper-parameter in *[train_dl]* can be assigned the number of initial epochs the tool would run the deeplearning model training.  
Note: User if provides some initial labelling in each cluster space would really improve the training results.
- *minimum_loss_earlystop*: PS tool will train the model for intial epochs as defined, but at any point during the training if the loss falls below the *minimum_loss_earlystop* hyper-parameter value in *[train_dl]* the training will converge.
- *num_epochs_earlystop* and *num_min_epochs* : these hyper-parameters under *[train_dl]* will be used for all subsequent trainings as the system does not need to run for huge number of epochs and can give a good result with a smaller epoch cycles.