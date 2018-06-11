# Switch Video on Looking at a certain Angle - Soft Cut

In this section we will show and explain the code that can make soft cuts in the way by looking at a certain angle, the shot of the video will change. Doing the switching of the shot in the same environment, we can then create soft cuts because the observer will not notice the switching between the videos, while the scene does change.

We have the next code, the first which is the basic code for switching shot, the second more complex where we swith to a certain shot by looking at a certain rectangle.

* [Switch one shot looking at certain angle](#angle)
* [Switch to specific shot looking at different rectangles](#rectangle)

## <a name="angle"></a> Switch one shot looking at certain angle

``` javascript
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Video;



public class VideoScript : MonoBehaviour
{

    public VideoPlayer VideoPlayer;

    // Use this for initialization
    void Start()
    {
        startTakeNumber(0);
    }

    // Update is called once per frame
    void Update()
    {
        updateVariables();
        checkAngles();
    }

    private void startTakeNumber(int numberOfTake)
    {
        VideoPlayer.url = "Assets/Footage/" + numberOfTake.ToString() + ".MP4";
        VideoPlayer.Play();
    }

    private void updateVariables()
    {
        //vAngle = GameObject.Find("Camera (eye)").transform.rotation.eulerAngles; //FOR STEAM VR WITH HEADSET
        vAngle = GameObject.Find("Camera").transform.rotation.eulerAngles; //FOR SIMULATOR USING VRTK
        Debug.Log(vAngle); 
    }

    private void checkAngles()
    {
        if (Mathf.Abs(vAngle.x - idealRotation.x) < vTriggerAngle.x && Mathf.Abs(vAngle.y - idealRotation.y) < vTriggerAngle.y && !switched)
        {
            startTakeNumber(1);
            switched = true;
        }
    }


    Vector3 vAngle = new Vector3(); //angles headset
    Vector3 vTriggerAngle = new Vector3(45, 45, 0); //the angle on which we trigger the changing to the other shot
    Vector3 idealRotation = new Vector3(0f, 180f, 0f);
    bool switched = false; //we need to use this boolean so that the shot only starts once, and not infinite times when 
                           //looking at the certain angle
}
```

## <a name="rectangle"></a> Switch to specific shot looking at different rectangles

Through the Unity GUI (see picture below), we can add an amount of rectangles that we will put somewhere on the 360° footage, so that once we look in a certain rectangle, a specific shot is being played. Through the GUI we can also adjust the size of the rectangles. So for example, if we have 3 rectangles 1,2 and 3 and the observer looks in rectangle n° 2, the video will be played that is named 2. This way we can add as many rectangles as we need.

![picture gui](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/angles_rectangles.PNG) ![picture drawing](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/angle_drawing.PNG)

The code (the explanation of the detecting rectangles code, you can find [here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Detecting-Rectangles-in-360)):

``` javascript
using System;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Video;

public class SwitchShotsInRectangles : MonoBehaviour
{
    public VideoPlayer videoPlayer;
    public List<ZoomPictureLocation> zoomPictureLocations = new List<ZoomPictureLocation>();

    [Serializable]
    public class ZoomPictureLocation
    {
        public Vector2 Vector_ZeroPoint = new Vector2(); //zero point where raster starts
        public Vector2 Vector_Spread = new Vector2(); //amount of dergees of turning head
    }

    // Use this for initialization
    void Start()
    {
        startTakeNumber(activeVideo);
    }

    // Update is called once per frame
    void Update()
    {
        updateVariables();
        for (int i = 0; i < zoomPictureLocations.Count; i++)
        {
            if (detector.checkForHitLocation(zoomPictureLocations[i].Vector_ZeroPoint, zoomPictureLocations[i].Vector_Spread, vAngle))
            {
                Debug.Log("IN: " + i);
                if (activeVideo != i) //if video already is being played, we do not need to start it again
                {
                    activeVideo = i;
                    startTakeNumber(activeVideo);
                }  
            }
        }
    }

    private void updateVariables()
    {
        //vAngle = GameObject.Find("Camera (eye)").transform.rotation.eulerAngles; //FOR STEAM VR WITH HEADSET
        vAngle = GameObject.Find("Camera").transform.rotation.eulerAngles; //FOR SIMULATOR USING VRTK
        //Debug.Log("vAngle X: " + vAngle.x + " Y: " + vAngle.y);
    }
    private void startTakeNumber(int numberOfTake)
    {
        videoPlayer.url = "Assets/Footage/" + numberOfTake.ToString() + ".MP4";
        videoPlayer.Play();
    }

    int activeVideo = 0;
    ZoomPictureDetector detector = new ZoomPictureDetector();
    Vector3 vAngle = new Vector3();
}
```