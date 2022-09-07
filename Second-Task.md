Although a binary classification is a good start, determining concentrations offers advantages. 

# Challenge
This task is about much more than just classifying an image. However, the experience you gained in the first task will help you with this one.
You receive datasets recorded from samples that were either containing no particles, particles of one physical size or mixtures of multiple physical sizes. Therefore, your system should be able to detect particles with different visibilities.

Below you can see a possible detection pipeline which contains different steps which can be followed to estimate the sizes of contained particles:
![Task2_pipeline_image](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/Task2_pipeline.png)

After the temporal preprocessing, a segmentation and detection of the segmented blobs takes place.
The single blob positions are stored for each frame individually and connected with those from previous or following frames, if there is a spatial overlap between them. The structure, which holds the positional and temporal information on overlapping blobs, is from now on called a trace.
The trace filter then sorts out traces that do not fulfil certain criteria, e.g., blobs that appear only for a very short time or do not contain the characteristic shape of particle time series. Some traces can therefore be removed when they are discovered to be falsely classified.

Feel free to deviate from this pipeline, where it makes sense to you. You may also create a completely different approach with a more accurate or faster detection system. Just make sure to be able to predict a number of particles from a given path containing a dataset.

**Syntax**\
Here you are free in the way you use the data. You can preprocess as in Task 1 and then continue in two dimensions until you include the raw data again to determine the particle counts. Alternatively, you can view the input directly in three-dimensional blocks of any size or, without using blocks, feed the raw images one by one into a recurrent network.


**Provided Code**
* the [particles_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/particles_dataset.py) which loads the raw data and the annotations it.
* [required by particles_dataset:] the [raw_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/raw_dataset.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task).
* [required by particles_dataset:] the [cvat_loader_util.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/cvat_loader_util.py) which loads annotation XML files and provides methods to get this data in a suitable format.
* the [preproc_transform.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/preproc_transform.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task)

**Restrictions**\
Make sure to use no more than 6GB VRAM and 8GB RAM.

**Efficient use of resources**\
The results of your system are the most important aspect, but also consider the resource consumption of your approach. Task 3 will be built on this task and requires a system that is executable on the Odroid N2+, an [embedded device](https://github.com/Konnsy/REAML2022-hackathon/wiki/Execution-on-emdedded-devices) with limited resources.
So, it makes sense to use resources efficiently already now, and keeping the next task in mind during development.

**Where to find the available datasets**\
[https://tu-dortmund.sciebo.de/s/EW5U8lRvjwo0JH4](https://tu-dortmund.sciebo.de/s/EW5U8lRvjwo0JH4)\
Please note that the annotations were made manually on preprocessed images that were calculated with a block size of 100 raw images. If you use other sizes, the number of frames on which particles are visible will change. 
Here also you are free to use the sets in the way you like: you decide about the split into training, validation and test sets. We recommend to start with training one or few sets in order to explore a sufficient model before training it with more data.

**Scoring**\
Your system will be evaluated on previously unknown datasets and has to predict the number of particles that can found starting from the raw data.
With a known number of particles and your predicted number, we calculate the difference\
`1.0 - abs(count_predicted - count_known) / max(count_predicted, count_known)`\
between these values to score your approach.


