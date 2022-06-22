# First Task

**Challenge**\
In this task of the hackathon we provide a small code environment that loads given training data and validation data and executes a classification network. There are two challenges for which you can submit model. You can also use one model for both challenges.
 
**Main challenge**\
Your main task is to make this binary discrimination between images with particles and images without particles as robust and reliable as possible.
To score the submitted model we utilize the F1-score. Among all submissions, we will determine the best model using previously unknown datasets.

**Optional challenge**\
For a mobile sensor system which it is desirable for the sensor for detecting virus particles to keep the computing unit small. For this reason, the approach developed should also be able to run on an embedded device, in this case an [Odroid N2+](https://www.hardkernel.com/shop/odroid-n2-with-4gbyte-ram-2/). This has only limited computing capacity - no CUDA-capable graphics card and only 4GB of RAM. In return, its physical dimensions are just as mean in terms of energy consumption.

**Data and Code Characteristics**\
You receive a dataset of already preprocessed images for training and another one for validating.
Feel free to augment the training data or change the training code as only your trained model and the corresponding code will be scored. Your starting point should be the network model located in "classifier.py".

Further explanation and visualization of the data recording process:
*  [Animation of the PAMONO Sensor recording particle images](https://tu-dortmund.sciebo.de/s/jedGvNecXDLWsn1)
* [Presentation (PDF) of the data characteristics](https://tu-dortmund.sciebo.de/s/70avZ47eY8PaHGI)


In [https://tu-dortmund.sciebo.de/s/IV5R5q5trCQnSgj9](https://tu-dortmund.sciebo.de/s/IV5R5q5trCQnSgj) (Password giRT%6fe$fre) you can find positive (dataset_pos, dataset_pos_test) and negative (dataset_neg, dataset_neg_test)  example images. Extract them to the code folder "HackathonREAML2022_Classification", since this is the given standard folder. Alternatively you can also change these paths as well as the output folder in "data_paths.py".

**Restrictions**\
Please make sure to use no more than 6GB VRAM and 6GB RAM.
In case you submit a model for execution on the Odroid, consider that only 4GB are available together as shared RAM/VRAM.

**Visualization**\
In this task, you can use the *writeImages *variable to write the classification of true positives, true negatives, false positives and false negatives after each epoch in order to see which images cause problems in your model.

**Libraries**\
In order to keep the results easier to compare, test system will use the libraries specified in the requirements.txt file.

Please refrain from relying on other libraries without asking. Contact us if you are not sure if you are allowed to use certain functionalities.

**In case of problems and questions**\
If you encounter problems with the provided code or data, or have questions, you can contact 
 konstantin.wuestefeld@tu-dortmund.de.
