Although a binary classification is a good start, determining concentrations offers advantages. 

Since the antibody layer used in the instrument reacts only to certain particles, knowledge about them can be combined with the detections to achieve verifiability of the results and to make statements about possible infectivity.
After calibration of the system with reference samples whose size distributions are known, detected size distributions can be used to check whether the predicted sizes are within the range plausible for a pathogen. In this way, outliers can be detected as false detections. 
The determined counts can also be linked to domain knowledge for plausibility checks and can help decide if critical thresholds for the infectivity are reached.
All this leads to a more informative and more trustworthy system.

# Challenge
This task is about much more than just classifying an image. However, the experience you gained in the first task will help you with this one.
You receive datasets recorded from samples that were either containing no particles, particles of one physical size or mixtures of multiple physical sizes. 

Below you can see a possible detection pipeline which contains different steps which can be followed to estimate the sizes of contained particles:
![Task2_pipeline_image](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/Task2_pipeline.png)

After the temporal preprocessing in this example pipeline, a segmentation and detection of the blobs that become visible by eye takes place.
The single blob positions are stored for each frame and connected with blobs from consecutive frames if there is a spatial overlap between them. The construct that holds the overlapping blobs with their temporal and spatial information is from now on called a trace.
The trace filter then sorts out traces that do not fulfil certain criteria, e.g., blobs that appear only for a very short time and can therefore be considered a false classification.

The difference between the mean value after and the mean value before the particle attachment is proportional to the actual particle size. 
By determining this value for each trace, we can eventually produce a size distribution that lists how often each particle size occurs in the sample under study.

Feel free to deviate from this pipeline where it makes sense to you. You may also create a completely different approach that leads to a more accurate or  faster detection system.

**Syntax**\
Here you are very free in the way you use the data. You can preprocess as in task 1 and then continue in two dimensions until you include the raw data again to determine the particle sizes. Alternatively, you can view the input directly in three-dimensional blocks of any size or, without using blocks, feed the raw images one by one into a suitable approach.

The only thing that is required is the output format: 
You have to provide a method "evaluate(folder_path)" that takes a path to the folder containing our test dataset and returns the count of spotted particles.

**Provided Code**
* the [particles_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/particles_dataset.py) which loads the raw data and the annotations it.
* [required by particles_dataset:] the [raw_dataset.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/raw_dataset.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task).
* [required by particles_dataset:] the [cvat_loader_util.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/cvat_loader_util.py) which loads annotation XML files and provides methods to get this data in a suitable format.
* the [preproc_transform.py](https://github.com/Konnsy/REAML2022-hackathon/blob/main/provided_code/preproc_transform.py) from [First Task](https://github.com/Konnsy/REAML2022-hackathon/wiki/First-Task)

**Restrictions**\
Make sure to use no more than 6GB VRAM and 8GB RAM.

**Efficient use of resources**\
The results of your system are the most important aspect, but also consider the resource consumption of your approach. Task 3 will be built on this task and requires a system that is executable on the Odroid N2+, an [embedded device](https://github.com/Konnsy/REAML2022-hackathon/wiki/Execution-on-emdedded-devices) with limited resources.
So, it makes sense to use resources efficiently already now, keeping the next task in mind during development.

**Where to find the available datasets**\
[https://tu-dortmund.sciebo.de/s/EW5U8lRvjwo0JH4](https://tu-dortmund.sciebo.de/s/EW5U8lRvjwo0JH4)\
Please note that the annotations were made manually on preprocessed images that were calculated with a block size of 100 raw images. If you use other sizes, the number of frames on which particles are visible will change.

**Scoring**\
Your system will be evaluated on prevously unknown datastes and has to predict the number of particles that can found starting from the raw data.
With a known number of particles and your predicted number, we calculate the difference between these values to score you approach.

