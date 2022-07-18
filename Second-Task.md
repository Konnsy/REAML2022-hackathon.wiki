Although a binary classification is a good start, determining concentrations and the sizes of particles offers several advantages. 

Since the antibody layer used in the instrument reacts only to certain particles, knowledge about them can be combined with the detections to achieve verifiability of the results and to make statements about possible infectivity.
After calibration of the system with reference samples whose size distributions are known, detected size distributions can be used to check whether the predicted sizes are within the range plausible for a pathogen. In this way, outliers can thus be detected as false detections. 
The determined counts can also be linked to domain knowledge for plausibility checks and the infectiousness of a sample can be estimated.


# Challenge
This task is about much more than just classifying an image. However, the experience you gained in the first task will help you with this one.
You receive datasets recorded from samples that were either containing no particles, particles of one physical size or mixtures of multiple physical sizes. Your system should be able to determine a size distribution. Here you can see example distributions visualized in histograms showing particle counts belonging to specific intensity intervals.
![size_histograms](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/size_histograms.png)

Determining these distributions can help determine if the detected sizes are plausible for specific pathogens which enable plausibility checks leading to a more trustworthy system. Additionally, the counts can specify a viral load to improve further plausibility checks considering domain knowledge on an infection and determine if critical thresholds for the infectivity of a tested person is reached.

Below you can see a possible detection pipeline which contains different steps which can be followed to estimate the sizes of contained particles:
![Task2_pipeline_image](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/Task2_pipeline.png)

After the temporal preprocessing in this example pipeline, a segmentation and detection of the blobs that become visible by eye takes place.
The single blob positions are stored for each frame and connected with blobs from consecutive frames if there is a spatial overlap between them. The construct that holds the overlapping blobs with their temporal and spatial information is from now on called a trace.
The trace filter then sorts out traces that do not fulfil certain criteria, e.g., blobs that appear only for a very short time and can therefore be considered a false classification.
The last step is the calculation of the relative particle sizes. Since one trace is seen as one particle, we can determine particle sizes as intensity differences between the times before and after the particle attaches.
To accomplish this, we consider the area in which the particle of interest appears spatially and average this value for each frame. 
We can then look at these values over time and detect a step in the time series:
![step example image](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/intensity_over_time.png)


The difference between the mean value after and the mean value before the particle attachment is proportional to the actual particle size. 
By determining this value for each trace, we can eventually produce a size distribution that lists how often each particle size occurs in the sample under study.

Feel free to deviate from this pipeline where it makes sense to you. You may also create a completely different approach that leads to a size distribution in a more accurate or a faster way.

**Syntax**\
Here you are very free in the way you use the data. You can preprocess as in task 1 and then continue in two dimensions until you include the raw data again to determine the particle sizes. Alternatively, you can view the input directly in three-dimensional blocks of any size or, without using blocks, feed the raw images one by one into a suitable approach.

The only thing that is required is the output format: 
You have to provide a method "evaluate(fp)" that takes a path to the folder containing our test dataset and returns a list containing one intensity difference per detected particle.
For example, if you have detected three particles with differences 40, 65 and 200, you should output a list [40, 65, 200].

**Provided Code**
* the [particles_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/particles_dataset.py) which loads the raw data and the annotations it.
* [required by particles_dataset:] the [raw_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/raw_dataset.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task).
* [required by particles_dataset:] the [cvat_loader_util.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/cvat_loader_util.py) which loads annotation XML files and provides methods to get this data in a suitable format.
* the [preproc_transform.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/preproc_transform.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task)

**Restrictions**\
Please make sure to use no more than 7GB VRAM and 8GB RAM.

**Efficient use of resources**\
The results of your system are the most important aspect, but also consider the resource consumption of your approach. Task 3 will build on this task and requires a system that is executable on the Odroid N2+, an [embedded device](https://github.com/Konnsy/REAML2022-hackathon/wiki/Execution-on-emdedded-devices) with limited resources.
So it makes sense to use resources efficiently already now and to keep the next task in mind during development.

Ensure that your model can handle limited resources while keeping a high reliability and execution speed. Our system of choice is the Odroid N2+ which is described in 

**Where to find the available datasets**\
[https://tu-dortmund.sciebo.de/s/EW5U8lRvjwo0JH4](https://tu-dortmund.sciebo.de/s/EW5U8lRvjwo0JH4)\
Please note that the annotations were made manually on preprocessed images that were calculated with a block size of 100 raw images. If you use other sizes, the number of frames on which particles are visible will change.

**Scoring**\
TODO


Before you start: Have a look at the [Libraries](https://github.com/Konnsy/REAML2022-hackathon/wiki/Libraries) section for information on the allowed libraries.