After uploading images and making patches, View Embed option gets activated.
On View Embed page user would be able to Train DL model and Embed Patches. Begin labelling the objects.

##### 1.Train DL and Embed Patches
* Train DL : Is unsupervised deep-learning model training of the patches, to group them based on the morphology, color and other properties of the objects. Note stain of the image plays a major role here, hence stain normalization is a very important.
* Embed Patches : Generates a UMAP in a 2D space for the patches, and user will see a 2 dimensional scatter plot being visible on the screen.
<div align="center">
    <img src="images/view_embed/train_embed.gif"/>
</div>

###### 2.Show Patches
Once the plot is generated, user can quickly check the distribution of objects in the plot using Show Patches option. This helps decide which area to begin labelling at. User would lasso on the selected area and grid plot will be populated with all the patches and labelling options will be enabled.
<div align="center">
    <img src="images/view_embed/show_patches_and_labelling.gif"/>
</div>

###### 3. Filtering
User has options to filter the plot correctly to be able to pick the patches they want to see and label efficiently.
<div align="center">
    <img src="images/view_embed/filtering_labelling.gif"/>
</div>
For a better understanding, the user also has an option to add label names to the classes. 
Tool also has a list of short cuts added which will help label faster, and save time.
<div align="center">
    <img src="images/view_embed/help_shortcuts.gif"/>
</div>

###### 4. Re Train and Embed Patches
After labelling a small amount, user should re train the deeplearning model, which will consider the labels and do a semi supervised training, and a re-embed will have the clusters more enhanced and grouped together further helping the user labelling.
A quick view of show patches show the distribution after iterative training and embedding.
<div align="center">
    <img src="images/view_embed/show_patches_training_embed_iteration1.png"/>
</div>
###### 5. Class distribution Enhanced.
<div align="center">
    <img src="images/view_embed/patches_class_lymphocytes.png"/>
</div>
<div align="center">
    <img src="images/view_embed/patches_class_nonlymphocytes.png"/>
</div>

###### 6. Search Patches
PS also has a feature called Search Patches, this feature helps search similar patches based on the image provided by the user.
<div align="center">
    <img src="images/view_embed/search_patches.gif"/>
</div>