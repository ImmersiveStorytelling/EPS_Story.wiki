# Manager Script

``` javascript
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Video;

public class VideoScript : MonoBehaviour {

    public VideoPlayer VideoPlayer;

	// Use this for initialization
	void Start () {
        setStates();
        checkParametersOfStates();
        setStartState();
        currentState.StartState();
    }
	
	// Update is called once per frame
	void Update () {

        //Here the Manager script waits for the reply ('True') of the State to switch to the next state
        if (currentState.IsFinished()) 
        {
            changeToNextState();
            currentState.StartState(); //initialize new state
        }
        currentState.RunState(); //in this function is the code that needs to run once a frame
    }

    //In this method we will put in all the states we need.
    private void setStates()
    {
        states = new AbstractState[amountOfStates];
        states[0] = new StatePlayVideo(0, VideoPlayer, "test1", 2000);
        states[1] = new MirrorState(1, VideoPlayer, "test2", 2000);
        //states[2] = new StatePlayVideo(2, VideoPlayer, "welding", 2000);
        amountOfStates = states.Length;
    }

    //This method is not mandatory, though can be used for debugging and checking if all parameters are set correctly
    private void checkParametersOfStates()
    {
        for (int i = 0; i < amountOfStates; i++)
        {
            if (!states[i].CheckParameters())
                Debug.LogError("Parameters of state " + states[i] + " are set wrong or are incomplete.");
        }
    }
    
    //In this method we will set the starting state which starts at 0 and assign this starting state to the currenState.
    private void setStartState()
    {
        currentStateNumber = 0;
        currentState = states[currentStateNumber];
    }

    //When a state has returned 'True' on being finished, this state will stop and reset the finished state (so that it 
    can be used again afterwards and then switch to the next state.
    private void changeToNextState()
    {
        currentState.StopState();

        if (currentStateNumber < amountOfStates - 1)
            currentStateNumber++;
        else
            currentStateNumber = 0;

        currentState = states[currentStateNumber];
    }

    AbstractState[] states;
    int amountOfStates = 2;
    int currentStateNumber;
    AbstractState currentState;

}
```
