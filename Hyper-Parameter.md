### Hyper-Parameter Explanation 
PS is shipped mostly fully configured and the few *hyper-parameters* of interest are easily modifiable via the configuration file. 
These hyper-parameters can be modified in the *config.ini* file for below sections
- [common]
- [flask]
- [train_dl]
- [make_embed]

---
> *[common]*  
- *patchsize*: Currently the tool supports patch of size 32, 64 and 256 px.  
When labelling different cells/object types, user needs to adjust the patchsize to be able to view the object correctly while assigning a label.  
Example - cells like lymphocytes could do with a patchsize of 32 px, but for objects like a Glomeruli a patchsize of 256 px would be appropriate. 

>  *[flask]*
- *port*: By default PS tool is configured to run on this port, but user can change it based on his/her requirement.

> *[train_dl]*  

PS tool comes with 3 types of approaches AutoEncoder, Barlow Twins, SimCLR.  
- *train_script_name*: can be assigned the approach suited for your project.
- *embed_script_name* hyper-parameter in *[embed]* should be assigned the same approach as used for Train.  

Eg:  
*train_script_name* = ./approaches/simclr/train_dl_simclr.py*  
*embed_script_name* = ./approaches/simclr/make_embed_simclr.py*

- *numepochs_inital*: can be assigned the number of initial epochs the tool would run the deeplearning training.  

- *minimum_loss_earlystop*: PS tool will train the model for *numepochs_inital* epochs as defined, but at any point during the training if the loss drops below the *minimum_loss_earlystop* it will converge and will not go to the end.

- *prev_model_init*: can be set to True/False, if set to True will use previous trained model to init the new model and will run *numepochs* and allow to converge faster

- *numepochs*, *num_epochs_earlystop* and *num_min_epochs* : these will be used for all subsequent trainings if *prev_model_init* is set to *True*.

- *unlabeled_percent* : helps scale the amount of unlabelled data to match more accurately the amount of labelled data, and will heavily reduce the further downstream computation. Values could be 1 = 100%, 2 = 200%, .5 = 50%  

> *[embed]*  
- *embed_script_name*: should be assigned the same approach as used for *train_script_name* under *[train_dl]*.  
- *dimredux* : user can set a desired dimensionality redux which will use the PCA(principal component analysis).
Eg: If *codesize* under *[common]* is set to 32 for associated output, setting a *dimredux* down to 4, 8, 16 will use PCA and create a UMAP in a lower embedding space.

