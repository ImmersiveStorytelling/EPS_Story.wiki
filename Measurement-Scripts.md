# Measuring Data 

In some cases recording data could be very valuable for certain research purposes and projects. Capturing data, we could for instance visualize the attention of the observer. Tracking the headset angles gives us the raw data which we can collect and then use to build visual presentations on it.

To see how to collect angle data of the headset in an excel file, [click here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Measuring-Headset-Angles-(excel)).

To see how to put this data into a visual heatmap, [click here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Measuring-Headset-Angles-(heatmap)).

## Manager structure

Although we have not fully finished this because of changing of plans, we have thought about a system where we could measure a lot of data for doing user testing on certain videos. Conducting tests on a certain video, measuring certain data could be really valuable for research purposes. Using the Manager structure (as explained [here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Code-Structure)), we can have a manager script managing all the measurement scripts.

The idea we had we can see in the picture below.

![measurement scripts manager](https://github.com/ImmersiveStorytelling/EPS_Story/blob/wiki/Wiki/measurementscripts_manager.PNG)

The main script runs through all the subscripts that have the code to measure something specific. This way the code can be used regularly for other projects adding or removing specific scripts so to only measure what is needed. Each script will then call upon the script 'FileWriter' to write its data to an excel file (.csv).

To keep the code clean, reusable and easy to read, every measurement script should only measure one single parameter. If another parameters needs to be measured, another script will have to be made.

 