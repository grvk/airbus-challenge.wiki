Disorganized ideas/tasks:

Loaders:
* Write a loader for classification task
* Write a loader for segmentation task
* Loaders must return same number of images for all classes (with ships and without)
* Consider data augmentation: vertical/horizontal flips (x4)
* Consider addition of augmentation to increase scale (Classification task only)

Trainer:
* Create a trainer that upon each epoch:
  * Keeps storing loss on the train dataset
  * Keeps storing on the val dataset
  * Stores how long it took to execute the iteration/epoch
  * Allows to choose parameter update techniques
  * Saves back-up every X epochs (configurable): must save history of train and val losses as well as parameters.

Notes:
* Before training each model, it needs to be overfit on a small subset of data: 900 images with ships, 900 without, and 200 for validation (100 with ships and 100 without)
* Split the whole set into 2: 90% for the train set and 10% for testing across different approaches
* Split the train set into 2 as well: 80% for training and 20% for validation
* In each dataset the split between images with ships and without should be equal 

Models:

* **Baseline:** Use VGG16 pre-trained on ImageNet. Convert it to FCN8s. Use max amount of non-augmented data such that the number of images with ships and without were equal. Train for segmentation
* Augment data: original, vertical, horizontal flips, 2x upscale, Gaussian noise. Should have 5x more data. Use VGG16 pre-trained on ImageNet. Convert it to FCN8s. Train for segmentation.
* _Draw a conclusion whether data augmentation helped_
* Augment data to have 5x more images. Init VGG16 with Xavier distribution. Convert for FCN8s. Train for segmentation.
* _Draw a conclusion whether training from scratch helped_
* Use the best way to train VGG16 for classification (whether from scratch or using pre-trained ImageNet; with augmented data or not). ** Store this classifier **
* Reuse the classifier above. Fine tune it, and train for segmentation **only** on the images with ships (not sure yet whether to use augmented data or not. Depends on the earlier results)
  * Based on the obtained results consider whether reusing a classifier trained on the images without ships defeats the purpose of training the segmentation model on the ships only
* Compare results between best solo FCN and combination of the classifier + FCN
* Train ResNet50 and ResNet101 to classify images (not sure yet whether to use pre-trained models on ImageNet or not)
* Compare classification accuracy between ResNet's and stored best VGG16 classifier
* Evaluate accuracy of the best classifier & segmentation model and best segmentation model solo
* Train UNet
  * To augment data or not? 
  * To train on the whole train data set or just the one with ships only?
* Modify VGG-16 to work with bigger resolutions, and try to perform segmentation with it

Presentation Slides:
* Introduce the dataset and the problem
* Tell the best public results by others
* Goals

Goals
* Two potential approaches. Evaluate them:
  * Segment
  * Classify > Segment
    * Input image > classify whether it has a ship or not > if not we're done; if it has, feed to segmentation model
    * How do we train the segmentation model in this case? Do we train it on whole dataset (with ships and without) or do we just train it on the dataset with ships only?
* Evaluate whether data augmentation helps. Especially in case of scaling
* Considering we have enough data, does training from scratch help or not?
* Does training on data with ships only give different results compared to training on the data with and without ships? 





