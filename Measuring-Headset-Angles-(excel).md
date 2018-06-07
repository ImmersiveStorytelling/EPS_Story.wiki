# Measuring Headset Angles and write data in a csv file

``` javascript
using System.Collections;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using UnityEngine;

public class MeasureHeadMovementScript : MonoBehaviour {

	void Start () {
        createNewCsvFile(); //On start up of the program, the new csv file will be created
        stopwatch.Start(); //we track current time with the use of a stopwatch
	}
	
	void Update () {
        
        updateVariables();
        writeNewLineToCsv(frameNumber, currentTimeInMs, vAnglesHeadSet);
	}

    //Once every frame we will update all the variable we need to be able to measure or that are need to be measured
    void updateVariables()
    {
        vAnglesHeadSet = GameObject.Find("Camera (eye)").transform.rotation.eulerAngles; //FOR STEAM VR WITH HEADSET
        //vAnglesHeadSet = GameObject.Find("Camera").transform.rotation.eulerAngles; //FOR SIMULATOR USING VRTK
        frameNumber++;
        currentTimeInMs = stopwatch.ElapsedMilliseconds;
    }

    //In this method we create a new csv file and will automatically generate a name combined of kind of script and date 
    //and time on which it was created, making sure that each file is unique and does not collide with other files
    void createNewCsvFile()
    {
        dateTime = System.DateTime.Now.ToString("dd-MM_hhumm");
        StringWriter csvTitle = new StringWriter();
        csvTitle.WriteLine("FrameNumber;Time(ms);xAngle(°);yAngle(°);zAngle(°);Right/Left;Up/Down;TiltRight/TiltLeft");
        csvPath = "Assets/MeasurementData/M_HeadMovement_" + dateTime + ".csv";
        File.AppendAllText(csvPath, csvTitle.ToString());
    }

    //In this method we will write (every frame) the current framenuber, time in ms and the angles on that moment
    void writeNewLineToCsv(int frameNumber, long currentTimeInMs, Vector3 angles)
    {
        UnityEngine.Debug.Log("X: " + angles.x + " Y: " + angles.y + " Z: " + angles.z);
        StringWriter csvTitle = new StringWriter();
        csvTitle.WriteLine(frameNumber + ";" + currentTimeInMs + ";" + (int)angles.x + ";" + (int)angles.y + ";" + (int)angles.z + ";");
        File.AppendAllText(csvPath, csvTitle.ToString());

        setPreviousAngles(angles);
    }

    //For debugging purposes we can use this method to save and log the previous angles
    void setPreviousAngles(Vector3 angles)
    {
        vAnglesHeadsetPrevious = angles;
        UnityEngine.Debug.Log("Previous: X: " + vAnglesHeadsetPrevious.x + " Y: " + vAnglesHeadsetPrevious.y + " Z: " + vAnglesHeadsetPrevious.z);
    }

    Stopwatch stopwatch = new Stopwatch();
    long currentTimeInMs = 0;
    int frameNumber = 0;
    Vector3 vAnglesHeadSet = new Vector3();
    Vector3 vAnglesHeadsetPrevious = new Vector3();
    string dateTime;
    string csvPath;
}
```

The output of this script running we can see in the picture below:

![picture output](https://github.com/ImmersiveStorytelling/EPS_Story/blob/wiki/Wiki/measuringheadsetanglesexcel_output.PNG)

