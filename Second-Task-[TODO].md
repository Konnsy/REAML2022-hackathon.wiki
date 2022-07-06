# Challenge
This part is about much more than just classifying an image. However, the experience you gained in the first task will help you with this issue.
You receive datasets recorded from samples that were either containing no particles, particles of one physical size or mixtures of multiple physical sizes. Your system should be able to determine a size distribution. Here you can see such a size distribution belonging to a sample containing 100nm, 200nm and 300nm particles:

**TODO: ADD IMAGE**

The histogram shows the number of particles belonging to different size intervals. In this way we can determine if the detected sizes are plausible for specific pathogens which enable plausibility checks leading to a more trustworthy system. Additionally, the counts can specify a viral load to improve further plausibility checks considering domain knowledge on an infection and determine if critical thresholds for the infectivity of a tested person is reached.

![Task2_pipeline_image](https://github.com/Konnsy/REAML2022-hackathon/blob/main/wiki/figures/Task2_pipeline.png)

**Syntax**\
Here you are very free in the way you use the data. You can preprocess as in task 1 and then continue in two dimensions until you include the raw data again to determine the particle sizes. Alternatively, you can view the input directly in three-dimensional blocks of any size or, without using blocks, feed the raw images one by one into a suitable approach.

