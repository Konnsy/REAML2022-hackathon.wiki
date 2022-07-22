An important goal of the first task of the hackathon is to get acquainted with the data and the difficulties associated with it.
You receive a code frame that is missing a neural network to calculate a binary classification, while the training and evaluation parts are already given. Also look at the preprocessing. Maybe you can also improve this part or even implement a completely different idea for the analysis.
Creative solutions can pay off, but also require a good understanding of the data.

**Challenge**\
In this task of the hackathon we provide positive and negative datasets containing raw images, i.e., the recordings that were not preprocessed. 
Your task is to classify for each example if particles of interest can be recognized in it.
Besides the advantage of being able to classify samples with a direct classification of infected/non-infected samples, the first task should help you become familiar with the data and thereby also lay a foundation for the second task.

Since you cannot spot the particles on a raw image, you have to use a temporal preprocessing before a 2d classification or consider a spatiotemporal (threedimensional) input in your model. You may use the approach from the presentation or come up with an own solution.

Make the discrimination between samples with particles and samples without particles as reliable as possible. To score the submitted model we will calculate the share of correctly classified images in new datasets where the background characteristics may differ from those in the training data.
Feel free to augment the training data and to experiment with your training code since only your final classification method will be scored.

![Task1 example pipeline](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/Task1_pipeline.png)

**Syntax**\
Your system has to take a tensor of size (b, w, x, y) for batch size b, block size w and image dimensions x and y. With this input it has to output a tensor of size (b, 1), where the values have to be between 0 and 1 to represent a confidence that a particle is contained (higher confidence means higher trust in the presence of at least one particle).

**Provided Code**\
In [task1_code_frame](https://github.com/Konnsy/REAML2022-hackathon/main/provided_code/code_snippets/task1_code_frame) you can find a code frame to start with. The only operation that is not implement is the classification method. 
Try to find a good solution for this. It may also be worth taking a closer look at the timing information. Feel free to get creative and replace any parts except the dataset in [raw_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/main/provided_code/code_snippets/raw_dataset.py). This should remain the same for a good comparability including the given window size of 60 frames.

**Restrictions**\
Please make sure to use no more than 7GB VRAM and 8GB RAM.

**How to obtain the datasets**\
In [https://tu-dortmund.sciebo.de/s/IV5R5q5trCQnSgj9](https://tu-dortmund.sciebo.de/s/IV5R5q5trCQnSgj) (Password giRT%6fe$fre) you can find positive (dataset_pos, dataset_pos_test) and negative (dataset_neg, dataset_neg_test)  example images.

**Scoring**
All submissions will be evaluated on previously unknown datasets. 
To score the predictions we will calculate the accuracy (tp / (tp + fn) + tn / (tn + fp)) * 0.5 that gives the share of correct positive and negative examples classified correctly (normalized by the total counts).
The total accuracy is calculated as the mean over all dataset accuracies.




