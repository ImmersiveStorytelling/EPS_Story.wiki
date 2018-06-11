# Detection of rectangles in a 360° video

### The idea

This wart part of an idea for a scene which we not have fully developed because the scene got deleted from the script. 

The idea was that you were standing in a room, and when you would look at a certain point in the video for a small amount of time, the video would zoom in on that specific point so that you were able to get a better look (through an image with a higher resolution).

The basic code though, has been written and can be reused for other purposes. We used it in a piece of code where we can switch shots depending on which rectangles the observer is looking at. [Click here ](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Switch-Video-On-Looking-Angles---Soft-Cut) for the code.

### The code

Through the code you see below, you can add location on which to zoom in the list. In the Unity GUI you can choose the amount of locations and for each location you will have to fill in the zeropoint (left-bottom point of the rectangle) and the length of both the x and y variable of the rectangle (spread).

``` javascript
    public List<ZoomPictureLocation> zoomPictureLocations = new List<ZoomPictureLocation>();
    public Camera cam;

    [Serializable]
    public class ZoomPictureLocation
    {
        public Vector2 Vector_ZeroPoint = new Vector2(); //zero point where raster starts
        public Vector2 Vector_Spread = new Vector2(); //amount of dergees of turning head
    }
```

![picture rectangle drawing](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/rectangle_drawing.PNG)

#### Full code detecting hit on rectangles

``` javascript
using System;
using System.Collections.Generic;
using UnityEngine;

public class VideoScript : MonoBehaviour {

    public List<ZoomPictureLocation> zoomPictureLocations = new List<ZoomPictureLocation>();
    public Camera cam;

    [Serializable]
    public class ZoomPictureLocation
    {
        public Vector2 Vector_ZeroPoint = new Vector2(); //zero point where raster starts
        public Vector2 Vector_Spread = new Vector2(); //amount of dergees of turning head
    }

    // Use this for initialization
    void Start () {

    }
	
    // Update is called once per frame
    void Update () {
        updateVariables();
        for (int i = 0; i < zoomPictureLocations.Count; i++)
        {
            if (detector.checkForHitLocation(zoomPictureLocations[i].Vector_ZeroPoint, zoomPictureLocations[i].Vector_Spread, vAngle))
            {
                //Here you can add in time check

                //This code runs when observer is looking inside the rectangle. Any actions to be taken should be written 
                //here.
                Debug.Log("object of picture to zoom on: " + i); //zoom in location
            }
            else
            {
                Debug.Log("OUT");
            } 
        }
    }

    private void updateVariables()
    {
        vAngle = cam.gameObject.transform.rotation.eulerAngles;
        //Debug.Log("vAngle X: " + vAngle.x + " Y: " + vAngle.y);
    }

    ZoomPictureDetector detector = new ZoomPictureDetector();
    Vector3 vAngle = new Vector3();
}
```

#### Full code with time check 

``` javascript
using System;
using System.Collections.Generic;
using UnityEngine;

public class VideoScript : MonoBehaviour {

    public List<ZoomPictureLocation> zoomPictureLocations = new List<ZoomPictureLocation>();
    public Camera cam;

    [Serializable]
    public class ZoomPictureLocation
    {
        public Vector2 Vector_ZeroPoint = new Vector2(); //zero point where raster starts
        public Vector2 Vector_Spread = new Vector2(); //amount of dergees of turning head
    }

    // Use this for initialization
    void Start () {

    }
	
	// Update is called once per frame
	void Update () {
        updateVariables();
        for (int i = 0; i < zoomPictureLocations.Count; i++)
        {
            if (detector.checkForHitLocation(zoomPictureLocations[i].Vector_ZeroPoint, zoomPictureLocations[i].Vector_Spread, vAngle))
            {
                if (startTime <= 0)
                {
                    startTime = DateTime.Now.Millisecond;
                    Debug.Log("IN");
                }

                currentTime = DateTime.Now.Millisecond - startTime;
                Debug.Log("currentTime: " + currentTime);

                if (currentTime > durationForShowingPicture)
                {
                    //Debug.Log("object of picture to zoom on: " + i); //zoom in location
                }
            }
            else
            {
                startTime = 0;
                Debug.Log("OUT");
            } 
        }
	}

    private void updateVariables()
    {
        vAngle = cam.gameObject.transform.rotation.eulerAngles;
        //Debug.Log("vAngle X: " + vAngle.x + " Y: " + vAngle.y);
    }

    ZoomPictureDetector detector = new ZoomPictureDetector();
    Vector3 vAngle = new Vector3();
    int startTime; //time in ms
    int currentTime;
    int durationForShowingPicture = 5000; //2 seconds
}
```