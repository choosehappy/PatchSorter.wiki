We provide a step-by-step user manual here. The user needs to install *python3.8*.
##### 1. Divide Whole Slide Images into image tiles
Please [refer](https://github.com/choosehappy/QuickAnnotator/wiki/User-Manual#1-divide-whole-slide-images-into-image-tiles)for instructions

##### 2. Open terminal, go to PS's directory
```
cd PatchSorter
python PS.py

##### 3. Open Chrome, go to
```
http://localhost:5555
The user could change the port number in the *config.ini* file.

##### 4. Create a new project, add images to the project
<div align="center">
    <img src="images/UserManual_CreateProjectandUploadImage.gif"/>
</div>

* PatchSorter requires users to upload images and masks, supported types of masks are *QuickAnnotator Masks*, *Binary Mask*, *Labelled Mask* and *Indexed Mask*.
* User could drag drop images or could provide a folder path to upload from, or provide a comma seperated list of image and mask names with folder path.
* PatchSorter also supports uploaded pre-labelled data in form of a csv file.
refer to - https://github.com/choosehappy/PatchSorter/wiki/Upload-Image-Page for more details

##### 5. Make Patches, View Embed
The image below shows, make patches successfully completed, and the next step is *View Embed* which directs user to *Embedding Page*.

<div align="center">
    <img src="images/UserManual_Make_Patches.png"/>
</div>

##### 6. Train DL, Embed Patches
The image below shows, training DL successfully completed, and the next step is *Embed Patches* 

<div align="center">
    <img src="images/UserManual_Make_Patches.png"/>
</div>

After the patches are embedded, a 2D scatter plot with all the patches represented as dot will be presented to the user.
The patches will be clustered based on unsupervised Deep Learning Model and further labelling , re training and embedding they will be further seperated into homogenous clusters.