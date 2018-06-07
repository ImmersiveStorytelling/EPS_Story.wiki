# Measure FrameDelay of Device

Since all of us worked with different devices, it was helpful to get the Frame delay to see the performance of a certain device. This could be quickly used to get the specifics of different devices and see what projects could be ran on the different devices. Some devices were not strong enough dropping fps down to 10 or actually not being able to play the videos (in simulator). 

Except for getting an estimation about the specifics for each device running Unity projects (which differs for each device, even when hardware is good) this has no other purpose or value.

``` javascript
using System.Collections;
using System.Collections.Generic;
using System.Diagnostics;
using UnityEngine;

public class MeasureFrameDelayScript : MonoBehaviour {

    Stopwatch swIntervals = new Stopwatch();
    long total = 0;
    long average = 0;
    int frameNumber = 0;
    long highestDelay = 0;
    long fpsToAim = 0;


	void Start () {
        UnityEngine.Debug.Log("Start");
        swIntervals.Start();
	}


	void Update () {
        swIntervals.Stop();
        frameNumber++;

        UnityEngine.Debug.Log("frame: " + frameNumber + " + elapsed time in ms: " + swIntervals.ElapsedMilliseconds);

        total += swIntervals.ElapsedMilliseconds;
        average = total / frameNumber;

        UnityEngine.Debug.Log("average: " + average);

        if (swIntervals.ElapsedMilliseconds > highestDelay)
            highestDelay = swIntervals.ElapsedMilliseconds;

        UnityEngine.Debug.Log("highestDelay: " + highestDelay);

        fpsToAim = 1000 / average;

        UnityEngine.Debug.Log("fpsToAim: " + fpsToAim);

        swIntervals.Reset();
        swIntervals.Start();
    }
}

```