# Code Structure

* [Manager](#manager)
* [State](#state)
* [Array of States](#array)

In some cases a lot of different scripts are attached to a scene in the Unity project, but are not necessary to be ran all the time. We mainly focused on creating videos, therefore there would mainly run one piece of code at the same time. To keep a good oversight and having the code run clean and efficient, we set up a method where we use a Manager script that handles all other scripts. Only the Manager script inherits from Monobehaviour, meaning that inly the Manager script will be run once every frame. This enables us to choose which script we want to run in the update at any time.

![picture manager script](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/codestructure_manager.PNG)

### <a name="manager"></a>Manager

In the next piece of code, we can see what the Manager script runs in its Start() and Update() function that is being called once every frame. Making the VideoPlayer variable public, we can drag the existing VideoPlayer in the scene into the variable in the object where the script is attached to. This way we can pass the same VideoPlayer through all of the different scripts.

To see the complete code and explanation of the Manager script, [click here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Manager-Script).

``` javascript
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

        if (currentState.IsFinished())
        {
            changeToNextState();
            currentState.StartState();
        }
        currentState.RunState();
    }
```
In the Update() function, the Manager script waits for the current state to be finished. When a state is finished, it will return 'True' and the Manager script will activate the next state.

This way it is really easy to adjust and add new states accordingly the SOLID principals. We do this in next function setStates():

``` javascript
private void setStates()
    {
        states = new AbstractState[amountOfStates];
        states[0] = new StatePlayVideo(0, VideoPlayer, "test1", 2000);
        states[1] = new MirrorState(1, VideoPlayer, "test2", 2000);
        //states[2] = new StatePlayVideo(2, VideoPlayer, "welding", 2000);
        amountOfStates = states.Length;
    }
```

This way we only need to add or adjust a single line in the Manager script without influencing any of the code, thus making it open for extension and closed for modification.


### <a name="state"></a>State

A state is a script that handles its own unique code that has to be run at a certain moment only, thus in a certain stage of the video which we call state. In order for the Manager script to handle all the states have to behave the same through the same interfaces. Therefore we created an abstract class which will be the parent of all the states that need to inherit from. This way the parent script forces all the subscripts to implement certain interfaces so that the Manager script can handle all of them.

![picture abstract state](https://github.com/ImmersiveStorytelling/EPS_Story/blob/master/Wiki/codestructure_abstractstate.PNG)

To see the complete code and explanation of the AbstractState script, [click here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Abstract-State-Script).

``` javascript

    protected int _stateID;
    protected bool _stateFinished = false;
    protected VideoPlayer _videoPlayer;
    protected string _nameOfVideo;

    public virtual void StartState(){...}
    public abstract void RunState();
    public bool IsFinished(){...}
    public virtual void StopState(){...}
    public virtual bool CheckParameters(){...}
    protected void PlayVideoByName(VideoPlayer videoPlayer, string nameOfVideo){...}

```

#### Explaining the functions

``` javascript
public virtual void StartState(){...}
```
In this method you will start playing the video (base) with the possibility to override so that you can start certain variables (timers, counters, etc.)


``` javascript
public abstract void RunState();
```
In this method you will have to set the bool variable 'stateFinished' when the state is finished, so that you can switch to the next state.
    
``` javascript
public bool IsFinished(){...}    
```
With this method we can call up if states it finished to switch to next state, or if it still running.
    
``` javascript
public virtual void StopState(){...}    
```
With this method we will redefine all necessary variable to stop and reset the state to be able to switch to the next state and reuse this state.

``` javascript
public virtual bool CheckParameters(){...}    
```
This method will be used to check if all parameters exist or if they are set properly. This can be used to override and check for each state separate, which then can be run by the manager script to run over all methods.

``` javascript
protected void PlayVideoByName(VideoPlayer videoPlayer, string nameOfVideo){...}    
```
This method will be used to play any video by name for all the states, so it does has to be written again for every new state.

### <a name="array"></a>Array of States

Since now all the states have the same variables and functions as the Absract state, we can put all the states into an Array of AbstractState.

``` javascript
AbstractState[] states = new AbstractState[amountOfStates];
states[0] = new StatePlayVideo(0, VideoPlayer, "test1", 2000);
states[1] = new MirrorState(1, VideoPlayer, "test2", 2000);
states[2] = new StatePlayVideo(2, VideoPlayer, "welding", 2000);
```
Now they all are in one Array, we can then afterwards call upon the functions that are the same for each state (containing its own personal code). This way the Manager script can manage all the states, without interfering in any code for new states. This way the code keeps clean, easy to read, safe for working and actually more performant in this case (Monobehaviour).

``` javascript
for (int i = 0; i < states.Length; i++)
{
     states[i].Function();
}
```

    
