# Challenge
This part is about much more than just classifying an image. However, the experience you gained in the first task will help you with this issue.
You receive datasets recorded from samples that were either containing no particles, particles of one physical size or mixtures of multiple physical sizes. Your system should be able to determine a size distribution. Here you can see such a size distribution belonging to a sample containing 100nm, 200nm and 300nm particles:

![size_histograms](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/size_histograms.png)

The histogram shows the number of particles belonging to different size intervals. In this way we can determine if the detected sizes are plausible for specific pathogens which enable plausibility checks leading to a more trustworthy system. Additionally, the counts can specify a viral load to improve further plausibility checks considering domain knowledge on an infection and determine if critical thresholds for the infectivity of a tested person is reached.

![Task2_pipeline_image](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/Task2_pipeline.png)

**Syntax**\
Here you are very free in the way you use the data. You can preprocess as in task 1 and then continue in two dimensions until you include the raw data again to determine the particle sizes. Alternatively, you can view the input directly in three-dimensional blocks of any size or, without using blocks, feed the raw images one by one into a suitable approach.

The only thing that is required is the output format: TODO


**Provided Code**\
* the [raw_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/raw_dataset.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task) where you can use an arbitrary window size. There are no restrictions. If you want to load single images one after another, just set the window size to 1.
* the [preproc_transform.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/preproc_transform.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task)

**Restrictions**\
Please make sure to use no more than 7GB VRAM and 8GB RAM.

**Optional challenge**\
Ensure that your model can handle limited resources while keeping a high reliability and execution speed. Our system of choice is the Odroid N2+ which is described in [Execution on emdedded devices](https://github.com/Konnsy/REAML2022-hackathon/wiki/Execution-on-emdedded-devices).

**How to obtain the datasets**\
TODO

**Scoring**
TODO

**Libraries**\
In order to keep the results easier to compare, test system will have the libraries installed:
* pytorch
* numpy
* opencv
* scipy
* scikit-learn
* scikit-image
* pillow

Please refrain from relying on other libraries without asking. Contact us if you are not sure if you are allowed to use certain functionalities.
