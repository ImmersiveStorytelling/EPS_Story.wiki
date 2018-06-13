# Academy Video Code


For the mirror scene explanation [click here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Mirror-Mimicking).

* [VideoScript](#videoscript)
* [ImageLoader](#imageloader)

## <a name="videoscript"></a> VideoScript

``` javascript
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Video;

public class VideoScript : MonoBehaviour
{
    public VideoPlayer VideoPlayer;
    public Vector3 Vzp = new Vector3(); //zero point where raster starts
    public Vector2 Vsp = new Vector2(); //amount of dergees of turning head
    public Vector2Int NumberOfFrames = new Vector2Int(); //states the number of frames in rows and columns of head frames
    public GameObject Overlay;

    ImageLoaderScript imageloader;

    // Use this for initialization
    void Start()
    {
        startTakeNumber(0);
        imageloader = GetComponent<ImageLoaderScript>();
        setBoundaries_mimicingMirrorRaster();
        Overlay.GetComponent<MeshRenderer>().enabled = false;

    }

    // Update is called once per frame
    void Update()
    {
        updateVariables();
        if (VideoPlayer.frame >= beginFrameMirrorScene && VideoPlayer.frame <= endFrameMirrorScene)
        {
            Overlay.GetComponent<MeshRenderer>().enabled = true;
            setHeadFrame();
        }
        else if (Overlay.GetComponent<MeshRenderer>().isVisible)
        {
            Overlay.GetComponent<MeshRenderer>().enabled = false;
        }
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
    }
    private void setBoundaries_mimicingMirrorRaster()
    {
        vRefLower.x = Vzp.x;
        vRefUpper.x = setUpperBoundary(vRefLower.x, Vzp.x, Vsp.x);
        vRefLower.y = Vzp.y;
        vRefUpper.y = setUpperBoundary(vRefLower.y, Vzp.y, Vsp.y);
    }
    private float setUpperBoundary(float low, float zp, float sp)
    {
        float up = low + sp;
        if (up > 359)
        {
            up = up - 360;
        }
        return up;
    }

    private void setHeadFrame()
    {
        mimicFrame.x = checkRasterForFrame(vRefUpper.x, vRefLower.x, vAngle.x, NumberOfFrames.x, Vsp.x);
        mimicFrame.y = checkRasterForFrame(vRefUpper.y, vRefLower.y, vAngle.y, NumberOfFrames.y, Vsp.y);

        Debug.Log("picture to play: " + mimicFrame.y);
        playMimicFrame(mimicFrame);
    }
    private void playMimicFrame(Vector2Int mimicFrame)
    {
        string frameToPlay = "x" + mimicFrame.x + "y" + mimicFrame.y + ".png";

        imageloader.loadImage(mimicFrame);
    }
    private int checkRasterForFrame(float vRefUpper, float vRefLower, float vAngle, int numberOfFrames, float spread) 
    {
        if (vRefUpper > vRefLower) //raster between 0 - 360 degrees boundaries
        {
            if ((vAngle < vRefUpper) && (vAngle > vRefLower))
                return selectFrameFromRaster(vRefUpper, vRefLower, vAngle, numberOfFrames, spread);
            else
            {
                if (vAngle > vRefUpper)
                {
                    if ((vAngle - vRefUpper) < ((360 - vAngle) + vRefLower))
                        return 0;
                    else
                        return numberOfFrames - 1;
                }
                else
                {
                    if (((360 - vRefUpper) + vAngle) < (vRefLower - vAngle))
                        return 0; 
                    else
                        return numberOfFrames - 1;
                }
            }
        }
        else //raster crossing 0 - 360 boundaries
        {
            if ((vAngle < vRefLower) && (vAngle > vRefUpper))
            {
                if ((vAngle - vRefUpper) < (vRefLower - vAngle))
                    return numberOfFrames - 1;
                else
                    return 0;
            }
            else
                return selectFrameFromRaster(vRefUpper, vRefLower, vAngle, numberOfFrames, spread);
        }
    }
    private int selectFrameFromRaster(float vRefUpper, float vRefLower, float vAngle, int numberOfFrames, float spread)
    {
        if ((vRefUpper > vRefLower) || (vAngle > vRefLower))
            return numberOfFrames - 1 - (int)((numberOfFrames * (vAngle - vRefLower)) / spread);
        else
        {
            return numberOfFrames - 1 - (int)((numberOfFrames * (vAngle + (360 - vRefLower))) / spread);
        }
    }

    int beginFrameMirrorScene = 2939;
    int endFrameMirrorScene = 3357;
    Vector3 vAngle = new Vector3(); //angles headset
    Vector2 vRefUpper = new Vector2(); //point to reference to upper boundary => Vzp + vSp
    Vector2 vRefLower = new Vector2(); //point to reference to lower boundary => Vzp
    Vector2Int mimicFrame = new Vector2Int(); //this vector will hold the values of which to select the correct frame from
}
```

## <a name="imageloader"></a> ImageLoader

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
            string[] t1 = fn.Split(')');
            //Debug.Log(t1[0]);
            string[] t2 = t1[0].Split('(');

            int x = 0;
            int y = int.Parse(t2[1]);
            Debug.Log("FullName: " + file.FullName);
            images[x, y - 1] = LoadPNG(file.FullName);
        }
    }

    // Update is called once per frame
    void Update()
    {

    }

    public void loadImage(Vector2Int xy)
    {
        string filename = "pic (" + (xy.y + 1).ToString() + ").png";
        string filepath = "Assets/Footage/Mirror/" + filename;
        Debug.Log(filepath);


        if (images[0, xy.y] != null)
        {
            overlay.mainTexture = images[0, xy.y];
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