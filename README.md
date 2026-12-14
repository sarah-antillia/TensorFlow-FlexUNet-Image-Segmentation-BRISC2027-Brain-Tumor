<h2>TensorFlow-FlexUNet-Image-Segmentation-BRISC2027-Brain-Tumor (2026/12/15)</h2>
Toshiyuki Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>BRISC2027-Brain-Tumor</b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a 512x512-pixel PNG 
<a href="https://drive.google.com/file/d/12t1wk8m7HDJhPu30EzO2G8o0c29GiqLO/view?usp=sharing">
<b>BRISC2027-Brain-Tumor-ImageMask-Dataset.zip
</b>
</a> with colorized masks (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>)
which was derived by us from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/briscdataset/brisc2027">
 BRISC 2027
</a> by BRISC Dataset and 3 collaborators.
<br><br>
<hr>
<b>Actual Image Segmentation for BRISC2027-Brain-Tumor Images of 512x512 pixels</b><br>
As shown below, the inferred masks resemble the ground-truth masks except for the first case. <br>
<br>
<b>class_color_map={Meningioma: green, Glioma:yellow, Pituitary Tumor: magenta}</b><br><br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_00207_gl_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_00207_gl_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_00207_gl_ax_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_00473_me_co_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_00473_me_co_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_00473_me_co_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_00775_pi_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_00775_pi_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_00775_pi_ax_t1.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<h3>1. Dataset Citation</h3>
The dataset used here was derived from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/briscdataset/brisc2027">
 BRISC 2027
</a> by BRISC Dataset and 3 collaborators.
<br><br>
The following explanation (excerpt) was taken from the website above.
<br><br>
<b>
BRISC: Annotated Dataset for Brain Tumor Segmentation and Classification
</b>
<br>
Published in: Scientific Data (Nature Portfolio)<br>
DOI: https://doi.org/10.1038/s41597-026-06753-y<br>
<br>
Related study: An example application of the BRISC dataset to brain tumor segmentation and classification, with additional experiments that may serve as a reference for comparison:
Swin-HAFNet: A Hierarchical Multi-Task Transformer for Brain Tumor Segmentation and Classification
<br><br>
<b>Dataset overview</b><br>
BRISC 2 extends the BRISC MRI resource with curated, image-linked quantitative descriptors derived from contrast-enhanced T1-weighted MRI scans and tumor masks. It provides two-dimensional, pixel-based measurements for image-level analysis. 
The release also retains the classification and segmentation tasks in separate folders.
<br><br>
<b>Resource	Contents</b><br>
Curated descriptor cohort	4,550 image-mask pairs: 3,797 training and 753 test images<br>
Descriptor families	9 families represented by 18 algorithms<br>
Full representation	72 descriptor outputs<br>
Compact representation	18 predefined representative outputs<br>
Text summaries	4,550 summaries from each of two language models (9,100 in total)<br>
<br>
<b>Image tasks</b><br>
The MRI images are organized into two task directories. Each task contains separate train and test splits:
<br>
<pre>
classification_task/
├── train/
└── test/

segmentation_task/
├── train/
└── test/
</pre>
Classification: MRI images organized for tumor-category classification.<br>
Segmentation: Tumor-positive MRI images and their corresponding segmentation masks.<br>
The descriptor tables describe the curated segmentation cohort of 4,550 image-mask pairs. The classification and segmentation folders are provided as task-specific image resources; their contents should not be confused with the two descriptor CSV tables.
<br><br>
<b>License</b><br>
<a href="https://creativecommons.org/licenses/by/4.0/">Attribution 4.0 International (CC BY 4.0)</a>
<br>
<br>
<h3>
2. BRISC2027-Brain-Tumor ImageMask Subset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this BRISC2027-Brain-Tumor Segmentation model,
 please download our ImageMaskDataset from the Google Drive:  
 <a href="https://drive.google.com/file/d/12t1wk8m7HDJhPu30EzO2G8o0c29GiqLO/view?usp=sharing">
BRISC2027-Brain-Tumor-ImageMask-Subset.zip</a>.
Expand the downloaded and put it under the <b>./dataset</b> folder.
<br>
<pre>
./dataset
└─BRISC2027-Brain-Tumor
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>BRISC2027-Brain-Tumor Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/BRISC2027-Brain-Tumor_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is large enough to use for the
 training set of our segmentation model.
<br>
<br>
We generated our 
<a href="https://drive.google.com/file/d/12t1wk8m7HDJhPu30EzO2G8o0c29GiqLO/view?usp=sharing">
<b>BRISC2027-Brain-Tumor-ImageMask-Dataset.zip
</b> 
</a> with colorized masks from the original image and mask files in <b>segmentation_task</b> folder.
<br><br>
<h3>2.2 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the BRISC2027-Brain-Tumor TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 4
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (3,3)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for BRISC2027-Brain-Tumor 4 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
;BRISC2027-Brain-Tumor RGB color map dict for 1+3 classes.
;                     Meningioma: green, Glioma:yellow, Pituitary Tumor: magenta
rgb_map = {(0,0,0):0, (0, 255,0):1,(255, 255, 0):2, (255,0,255):3 }
</pre>
<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 
<!--
As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
-->
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 15,16,17)</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 31,32,33)</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was terminated at epoch 33.<br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/train_console_output_at_epoch33.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for BRISC2027-Brain-Tumor.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/evaluate_console_output_at_epoch33.png" width="1024" height="auto">
<br><br>Image-Segmentation-BRISC2027-Brain-Tumor

<a href="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this BRISC2027-Brain-Tumor/test was not low, 
and dice_coef_hybrid was not high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.0249
dice_coef_hybrid,0.8381
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for BRISC2027-Brain-Tumor.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for BRISC2027-Brain-Tumor Images of 512x512 pixels</b><br>
As shown below, the inferred masks look similar to the ground truth masks except for the first case.<br>
<br>
<b>class_color_map={Meningioma: green, Glioma:yellow, Pituitary Tumor: magenta}</b><br><br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_00040_gl_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_00040_gl_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_00040_gl_ax_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_00434_gl_co_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_00434_gl_co_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_00434_gl_co_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_01195_me_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_01195_me_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_01195_me_ax_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_01917_me_co_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_01917_me_co_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_01917_me_co_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_00744_pi_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_00744_pi_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_00744_pi_ax_t1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/images/brisc2027_03651_pi_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test/masks/brisc2027_03651_pi_ax_t1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/BRISC2027-Brain-Tumor/mini_test_output/brisc2027_03651_pi_ax_t1.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. TensorFlow-FlexUNet-Image-Segmentation-Figshare-BrainTumor</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Figshare-BrainTumor">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Figshare-BrainTumor
</a>
<br>
<br>
<b>2. TensorFlow-FlexUNet-Image-Segmentation-Brain-Tumor-MRI</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Brain-Tumor-MRI">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Brain-Tumor-MRI
</a>
<br>
<br>
<b>3. TensorFlow-FlexUNet-Image-Segmentation-BRISC2026-BrainTumor</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-BRISC2026-Brain-Tumor">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-BRISC2026-Brain-Tumor
</a>
<br>
<br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-BRISC2025-BrainTumor</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-BRISC2025-BrainTumor">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-BRISC2025-BrainTumor
</a>
<br>
<br>
<b>5. TensorFlow-FlexUNet-Image-Segmentation-Mixed-Brain-Tumor-MRI-Regenerated</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Mixed-Brain-Tumor-MRI-Regenerated">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Mixed-Brain-Tumor-MRI-Regenerated
</a>
<br>
<br>
<b>6. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>