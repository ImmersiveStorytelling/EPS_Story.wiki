# Example State Script

Here is an example of a state that plays a video for the amount of time that we choose in milliseconds. Once the duration of that time is passed, the state will be finished, return 'True' and the Manager will change the current state to the next state.

``` javascript
using System.Collections;
using System.Collections.Generic;
using System.Diagnostics;
using UnityEngine;
using UnityEngine.Video;

public class StatePlayVideo: AbstractState
{
    public StatePlayVideo(int stateID, VideoPlayer videoPlayer, string nameOfVideo, int timeOfVideoInMs)
    {
        _stateID = stateID;
        _nameOfVideo = nameOfVideo;
        _videoPlayer = videoPlayer;
        this.timeOfVideoInMs = timeOfVideoInMs;

        _stateFinished = false;
    }

    public override void RunState()
    {
        UnityEngine.Debug.Log("state " + _stateID);

        if (_videoPlayer.time * 1000 >= timeOfVideoInMs)
        {
            _stateFinished = true;
        }
        else
            UnityEngine.Debug.Log("time in ms elapsed: " + (int)(_videoPlayer.time * 1000));
    }

    int timeOfVideoInMs;
}
```

As we here see, the script is really short and easy to read because of the Manager method we are using. Only the personal code of the specific state itself is shown and all the other code is inherited from the AbstractState which contains all the rest of the code that still is usable in this state. 