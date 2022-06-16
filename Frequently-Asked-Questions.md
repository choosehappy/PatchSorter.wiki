We collect feedbacks and sorted them into a FAQ section here:

## How to Install PyTorch?
---
The general guides for installing Pytorch can be summarized as follows:
1. Check your NVIDIA GPU Compute Capability @ *https://developer.nvidia.com/cuda-gpus* 
2. Download CUDA Toolkit @ *https://developer.nvidia.com/cuda-downloads* 
3. Install PyTorch command can be found @ *https://pytorch.org/get-started/locally/* 
## How to keep track of model ID?  What do they mean? 
---
- For a given project, the database contains the latest model id under the "iteration" column.
- A model_id of -1 means no AI model has been trained at all.
- A model_id of 0 represents the initial autoencoder.
- A model_id of >=1 represents the deep learning iteration.


## How to install OpenSlide?
---
Since PatchSorter currently does not support WSIs, the users need to divide WSI into smaller image tiles.  

However, we received feedbacks that many *Windows* users had difficulty in *OpenSlide*. Therefore, we provide a detailed tutorial for installing and importing *OpenSlide* in *Windows*.
1. Find and install *OpenSlide Python* with proper python version @ *https://pypi.org/project/openslide-python/*
2. Find and install *OpenSlide Window Binaries* @ *https://openslide.org/download/*
3. Add *openslide\bin* to *system environment path*. (Many of our testers forget to add *OpenSlide* to *path*, so they could not import *OpenSlide* properly.)
```
    Control Panel -> System Properties -> Advanced -> Environment Variables 
    -> System variables -> *Path* 
```

<div align="center">
    <img src="images/OpenSlide_SystemPath.png"/>
</div>


## What are the various types of Mask image supported by PatchSorter(PS)?
PS supports four types of masks, 
1. QuickAnnotator Masks(Masks obtained out of QuickAnnotator) 
<div align="center">
    <img src="images/faq_images/qa_mask.png"/>
</div>
Some synthetic examples of QA mask.
<p float="left">
  <img src="images/faq_images/qa_gc_mask_syntetic1.png"/>
  <img src="images/faq_images/qa_gc_mask_syntetic2.png"/> 
  <img src="images/faq_images/qa_rgb_mask_syntetic2.png"/>
</p>

2. Binary Mask
<div align="center">
    <img src="images/faq_images/binary_mask.png"/>
</div>
Some synthetic examples of binary mask.
<p float="left">
  <img src="images/faq_images/binary_mask_syntetic1.png"/>
  <img src="images/faq_images/binary_mask_syntetic2.png"/> 
</p>

3. Indexed Mask
<div align="center">
    <img src="images/faq_images/indexed_mask.png"/>
</div>
A synthetic example of an indexed mask.
<p float="left">
  <img src="images/faq_images/indexed_mask_syntetic1.png"/>
</p>


4. Labelled Mask
<div align="center">
    <img src="images/faq_images/labelled_mask.png"/>
</div>
Some synthetic examples of labelled mask.
<p float="left">
  <img src="images/faq_images/labelled_gc_mask_syntetic1.png"/>
  <img src="images/faq_images/labelled_gc_mask_syntetic2.png"/> 
  <img src="images/faq_images/labelled_rgb_mask_syntetic3.png"/> 
</p>

## What is the format of File list Upload?
FileList - would contain 3 columns.
\
Column 1 - should contain image name with its absolute filepath \
Column 2 - should contain image mask name with its absolute filepath \
Column 3 - should contain image csvlabels file name with its absolute filepath. \
\
If user chooses not have a mask or a csvlabels file, that column should be left empty \
Example below is a file with no mask names
<div align="center">
    <img src="images/faq_images/file_list_image.png"/>
</div>


