# Mimicking Mirror

* [Idea](#idea)
* [Technical ](#tech)
     * [Footage](#footage)
     * [Tracking Headset Movement](#track)
     * [Image Loader](#image)
     * [Overlay Unity](#overlay)

## <a name="idea"></a> Idea

One of the succesful experiment we have conducted, and have used in our final result, is the experiment we called the mimicking mirror. In traditional movies working with mirrors always had a special trick to it in order to avoid the camera itself being reflected in the mirror. Workarounds for this could be filming at an angle, or even by completely removing the mirror and have a doppelganger mimicking the actor's movements. There are many tricks to it. 

During our process, we also bumped into the problem of the mirror reflecting the camera. Although in 360° videos this problem becomes far more complex and we cannot use the tricks of the traditional movies. First of all, we film everything around us so there is no way of building a setup making this possible without seeing it. The other issue is that the position of the observer is inside the video and not outside before a screen. And since it was the character from whose line of sight the observer was watching, we could not film from an angle but we had to place the camera right in front of the mirror. This was an issue for us.

We developed a solution by experimenting with an idea that was better than expected. Not only did we solve the mirror problem, this was also tactic to increase the immersion into the story. What we wanted to achieve, and which we did, was to mimick the observer's movement in the reflection of the mirror through the body of the character. So for example (as we only used the head), when the observer would look left, the reflection in the mirror would also look left (mirrored). When the observer would then move his/her head to the right, the reflection would copy the exact same movement making you feel that it is you in the mirror (thus pulling you right into the story).

In the experiment we used the movement of the head according the X- and Y-axis (up/down & left/right). In the final result we only used the Y-axis (left/right) because instead of a person, we used a mannequin that could only rotate its head left and right. For both it is the same way of working, explained below.

## <a name="tech"></a> Technical

Technically there were three main issues to deal with: hide the camera in the footage, tracking the observer's head movement and reflecting the observers head movement in a body reflection (of the character in the story).

### <a name="footage"></a> Footage

Here we tackle the first issue: hide the camera from the footage. Since we want the observer standing in front of the mirror, we have to put the camera right in front of it. This means that the camera itself will be filmed. To hide the camera, we need to do two things:

1. Film the position in front of the mirror with the camera in it, without the body to reflect. 
2. Take pictures of the body of the character you wish to use as a reflection (in our case we had for the experiment a real person and the final result a mannequin). Depending on the desired result, it may be many pictures to be taken to have a smooth movement of the reflection. The pictures needed are one of every position the body moves (from left to right and up to down). The pictures of the body must be taken in front of a green screen.

As the example in the picture below we must have a total of 35 pictures (7 left to right, 5 up to down). For each rectangle drawn, a picture must be taken of the body looking at those angles of that rectangular and this for each recatngle.

![picture footage](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/mirrormimicing_footage.PNG)

For a smooth movement of reflection in the final result, we have taken for the y-axis (left to right) a total of 29 pictures (and none for the x-axis since the mannequin could not move its head up and down). So with having both the mannequin and the camera in a fixed position (!!any movement of both will disturb the movement), we moved the head moving bit by bit until we have taken 29 pictures from complelety looking left to completely looking right.
Then two more things have to be done to continue the process:

3. Name all the pictures by their coordinates, taking the left bottom as the zero point, thus (0, 0). For example: "0_0.png", then "0_1.png" and "1_0.png" and so further for the whole grid of pictures. We will use later use the names of the pictures to select for using.
4. Cut out the body from the green screen and put it in an png file, so that everything around the mannequin is transparent.

### <a name="track"></a> Tracking Headset Movement

For measuring the head movement of the observer, we can track the headset angles of the VR equipment. We do this through Unity with the code below. Explanation is in the code with comments.

``` javascript
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Video;

public class VideoScript : MonoBehaviour {

    public VideoPlayer VideoPlayer;
    public Vector3 Vzp = new Vector3(); //zero point where raster starts
    public Vector2 Vsp = new Vector2(); //amount of dergees of turning head
    public Vector2Int NumberOfFrames = new Vector2Int(); //states the number of frames in rows and columns of head frames

    ImageLoaderScript imageloader; //see next point

    // Use this for initialization
    void Start () {
        startTakeNumber(1);
        imageloader = GetComponent<ImageLoaderScript>(); 
	}

    // Update is called once per frame
    void Update () {
        updateVariables(); //here we update all the variables that are variable
        setHeadFrame(); //through this function, we will calculate which frame we have to play for reflecting the movement 
    }

    private void startTakeNumber(int numberOfTake)
    {
        VideoPlayer.url = "Assets/Footage/" + numberOfTake.ToString() + ".MP4";
        VideoPlayer.Play();
    }

    private void updateVariables()
    {
        vAngle = GameObject.Find("Camera (eye)").transform.rotation.eulerAngles; //FOR STEAM VR WITH HEADSET
        //vAngle = GameObject.Find("Camera").transform.rotation.eulerAngles; //FOR SIMULATOR USING VRTK

        setBoundaries_mimicingMirrorRaster(); 
    }

    //We create a rectangle in which we track the headset movement. This will be located where the observer has the mirror
    //in sight
    //Since the mirror can be in different places for different videos, we have to make sure that we track the correct 
    //location of the mirror in the video. Also the dimensions can differ for each mirror, which we have to set.
    private void setBoundaries_mimicingMirrorRaster()
    {
        vRefLower.x = Vzp.x;
        vRefUpper.x = setUpperBoundary(vRefLower.x, Vzp.x, Vsp.x);
        vRefLower.y = Vzp.y;
        vRefUpper.y = setUpperBoundary(vRefLower.y, Vzp.y, Vsp.y);
    }

    //We know the lower boundary of the rectangle, which is the same coordinate as the zeropoint, however we do have to 
    //set an upper boundary as well. We calculate this by increasing the lower boundary with the spread (lenght the the 
    //axis.
    //We do have to keep in mind that when we reach 360°, it will jump back to 0°, meaning that we need to take this into
    //account in our calculations (SEE PICTURE BELOW FOR BETTER UNDERSTANDING (Github Wiki)).
    private float setUpperBoundary(float low, float zp, float sp)
    {
        float up = low + sp;
        if (up > 359)
        {
            up = up - 360;
        }
        return up;
    }

    //mimicFrame is a vector with its variables being the coordinates for the frames (pictures of the body). We pass the mimicFrame through the 
    //function to get the coordinates of the frame to play.
    private void setHeadFrame()
    {
        mimicFrame.x = checkRasterForFrame(vRefUpper.x, vRefLower.x, vAngle.x, NumberOfFrames.x, Vsp.x);
        mimicFrame.y = checkRasterForFrame(vRefUpper.y, vRefLower.y, vAngle.y, NumberOfFrames.y, Vsp.y);

        playMimicFrame(mimicFrame);
    }
    //here we use the imageloader (see next point)
    private void playMimicFrame(Vector2Int mimicFrame)
    {
        string frameToPlay = "x" + mimicFrame.x + "y" + mimicFrame.y + ".png";
        //UnityEngine.Debug.Log(frameToPlay);

        imageloader.loadImage(mimicFrame);
    }

    //This calculates whether the observer is looking in or outside of the rectangle, returning the coordinates for the 
    //outer frames (if in rectangle, we call function "selectFrameFromRaster()" for selecting correct frames)
    private int checkRasterForFrame(float vRefUpper, float vRefLower, float vAngle, int numberOfFrames, float spread)
    {
        if (vRefUpper > vRefLower) //raster between 0 - 360 degrees boundaries
        {
            if ((vAngle < vRefUpper) && (vAngle > vRefLower)) //INSIDE RASTER
                return selectFrameFromRaster(vRefUpper, vRefLower, vAngle, numberOfFrames, spread);
            else //OUTSIDE RASTER
            {
                //The next if/else checks whether we turn a complete circle from the back so that we can track whether 
                //to display looking completely left/down or completely right/up. If we don't check this, we could be
                //looking left while we turn from the right because we did no track the crossing of the left/down and 
                //right/up border
                if (vAngle > vRefUpper)
                {
                    if ((vAngle - vRefUpper) < ((360 - vAngle) + vRefLower))
                        return numberOfFrames - 1; //RETURN LAST FRAME (y: completely right, x: completely down)
                    else
                        return 0; //RETURN FIRST FRAME (y: completely left, x: completely up)
                }
                else
                {
                    if (((360 - vRefUpper) + vAngle) < (vRefLower - vAngle))
                        return numberOfFrames - 1;
                    else
                        return 0;
                }
            }
        }
        else //raster crossing 0 - 360 boundaries
        {
            if ((vAngle < vRefLower) && (vAngle > vRefUpper)) //OUTSIDE RASTER
            {
                if ((vAngle - vRefUpper) < (vRefLower - vAngle))
                    return numberOfFrames - 1;
                else
                    return 0;
            }
            else //INSIDE RASTER
                return selectFrameFromRaster(vRefUpper, vRefLower, vAngle, numberOfFrames, spread);
        }
    }

    //This function gets called when the observer looks inside the raster (rectangle of the mirror), it tracks the  
    //headset's angle and converts them into the coordinates for the frames (the named pictures)
    private int selectFrameFromRaster(float vRefUpper, float vRefLower, float vAngle, int numberOfFrames, float spread)
    {
        if ((vRefUpper > vRefLower) || (vAngle > vRefLower)) //When the headset angle **DOES NOT** cross the 360° border
            return numberOfFrames - 1 -(int)((numberOfFrames * (vAngle - vRefLower)) / spread);
        else //When the headset angle **DOES** cross the 360° border
        {
            return numberOfFrames - 1 -(int)((numberOfFrames * (vAngle + (360 - vRefLower))) / spread);
        }
    }

    Vector3 vAngle = new Vector3(); //angles headset
    Vector2 vRefUpper = new Vector2(); //point to reference to upper boundary => Vzp + vSp
    Vector2 vRefLower = new Vector2(); //point to reference to lower boundary => Vzp
    Vector2Int mimicFrame = new Vector2Int(); //this vector will hold the values of which to select the correct frame from
}

```

Picture for better understanding for calculations with the borders in the function setUpperBoundary():
![picture borders](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/mirrormimicing_borders.PNG)
![rectangle drawing](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/rectangle_drawing.PNG)

### <a name="image"></a> Image Loader

Whenever we have calculated the coordinates of the frame to be played with the previous code, we will call upon the imageloader (what is does is explained in [the next point](#overlay)) that connects the coordinates with the correct picture and displays it via an overlay on top of the 360° footage covering the camera.

We do this with next code:

``` javascript
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using System.IO;

public class ImageLoaderScript : MonoBehaviour
{
    public Vector2Int imageResolution;
    public Material overlay;

    Texture2D[,] images;
    VideoScript vs;
    Vector2Int frames;

    // Use this for initialization
    void Start()
    {
        vs = GetComponent<VideoScript>();
        frames = vs.NumberOfFrames;
        images = new Texture2D[frames.x, frames.y];

        DirectoryInfo d = new DirectoryInfo("Assets/Footage/Mirror/");
        FileInfo[] Files = d.GetFiles("*.png"); //Getting Image Files
        foreach (FileInfo file in Files)
        {
            string fn = file.Name;
            string[] t1 = fn.Split('.');
            //Debug.Log(t1[0]);
            string[] t2 = t1[0].Split('_');

            int x = int.Parse(t2[0]);
            int y = int.Parse(t2[1]);
            //Debug.Log(file.FullName);
            images[x, y] = LoadPNG(file.FullName);
        }
    }

    // Update is called once per frame
    void Update()
    {
         //since we do not use a manager script for this experiment, we implemented MonoBehaviour on this script. This
         //way it will setup on start and we can use the public functions, although we do not need this Update() function,
         //since the public function we be called once a frame in the other script already and only when it needs to be 
         //called.
    }

    public void loadImage(Vector2Int xy)
    {
        string filename = xy.x.ToString() + "_" + xy.y.ToString() + ".png";
        string filepath = "Assets/Footage/Mirror/" + filename;
        //Debug.Log(filepath);


        if (images[xy.x, xy.y] != null)
        {
            overlay.mainTexture = images[xy.x, xy.y];
        }
        else
        {
            Debug.Log("This image doesn't exist.");
        }

    }

    Texture2D LoadPNG(string filePath)
    {

        Texture2D tex = null;
        byte[] fileData;

        if (File.Exists(filePath))
        {
            Debug.Log("File exists");
            fileData = File.ReadAllBytes(filePath);
            tex = new Texture2D(imageResolution.x, imageResolution.y);
            tex.LoadImage(fileData); //..this will auto-resize the texture dimensions.
        }
        else
        {
            Debug.Log("FileNotFound");
        }
        return tex;
    }
}

```

### <a name="overlay"></a> Overlay Unity

So far we have made everything possible to work this experiment out, except for the actual displaying of the image on top of the 360° footage covering the camera.

![Picture overlaid onto 360 content](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/Unity_OverlayPicture.JPG)

To achieve this, we found a way to overlay the video with the transparent images live during playback in Unity. Originally, the VideoPlayer renders onto a RenderTexture, which is directly used as a skybox.

![Target the camera to render to a new texture](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/Unity_RenderTarget.jpg)

We added an extra layer into this project. Now the VideoPlayer renders to a Texture, which is displayed in equirectangular projection on a flat panel. Another panel with the transparent photo is put in front of this panel. Then an orthographic camera films the two panels and outputs this to the skybox.

![Orthographic camera filming composed scene](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/Unity_CompositeCamera.JPG)

It is important to note here that the composite panels have to be on a separate layer, so you can set the main VR camera to ignore this layer and only film the skybox.

![Composite Panel on a separate Layer](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/Unity_Layer.jpg)
