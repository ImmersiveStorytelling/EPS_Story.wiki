# Project Structure

In order to keep a clean and easy way of working with Unity Projects, we have set up a working space and a method that makes it easier, safer and faster to develop.

The current version of Unity we are working in is: 2017.3.1f1. 

We have created one template for all the Unity projects we initiated (which is stored on the Github Repo). In this template we added all the plugins we needed. Whenever an update was needed for a plugin, we then would only change it in the template so that all future projects copied from this template would always automatically be up to date containing all the necessary plugins and files. This saves a big amount of time and keeps everyone working on the same method.

![picture drawing](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/projectstructure_drawing.png)

In the template we have two plugins:

* ### SteamVR

SteamVR makes it for us possible to connect the VR gear (HTC Vive) with the video that is being played. SteamVR will detect, calibrate and run the VR setup and we will be able to look around in a video.

Here is [the link](https://github.com/ValveSoftware/steamvr_unity_plugin) to the plugin for the Unity projects.

* ### VRTK

VRTK is a VR Simulator. We have used this for developing purposes that could speed up the process of coding and also enabled us not to have expensive VR gear to be able to run through the videos. Using this simulator we were then could for each of us continue to work on our own devices and at home.

Here is [the link](https://github.com/thestonefox/VRTK) to the plugin for the Unity projects.

#### _Keep in mind:_

* In the template is a script named 'Videoscript' attached to the CameraRigs. This script is going to be the main script being active when the CamereRigs are active.

* Both of the plugins are automatically in the Template, however the VRTK plugin is only for developing purposes and can be deleted once the Unity project is finished. 
* While developing, only one of the two plugins can be active. SteamVR for when using the headset and VRTK for when using the simulator. By checking or unchecking the checkboxes next the object containing the plugins, you can choose which one to use. (See picture below.)

![picture checkboxes](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/projectstructure_checkboxes.png)

* Whenever we want to track data from the headset or the simulator, we also have to change a line of code in the videoscript so that it tracks the correct CameraRig. Like shown in the picture below, we can easily switch CameraRigs by uncommenting the line we need and uncommenting the line we do not need depending on which plugin we want to work with.

![picture code plugins](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/projectstructure_codeplugins.PNG)

* Since Unity uses scripts, we can attach a single script to different objects. Therefore we can easily write in the same script that is attached to both SteamVR and VRTK (unless we want to track data we have to change a line: see previous point).