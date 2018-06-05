# Unity Script Performance

### 1. [Consider not using Monobehaviours on everything ](https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/)

We can avoid this by using a Manager Script. For an example of the code, [click here](https://github.com/ImmersiveStorytelling/EPS_Story/wiki/Code-Structure).

### 2. [Arrays and Lists](https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/)
 - Never use foreach to iterate over a List. It is much slower than for(int i = 0; ......)
 - For collection with specific size, use Arrays and no lists => arrays are more performant

### 3. [Static Objects](https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/)
 - Check 'Static' box in top right corner of inspector tab of the object when object does not move

### 4. [Never use Unity's SendMessage() system ](https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/)

### 5. [Avoid using any sort of "Find()" method](https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/) to get references to other objects in your scene => use manager for instantiating entities and call manager

### 6. [Always cache your transform/rigidbody/renderer/etc components on Awake() or Start()](https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/) in order to use them later on Update()

### 7. For 360° videos only: delete all gameobjects in the project not related to VR. (Direction of light, Main Camera, ...)

### 8. [Avoid Allocating Memory](https://docs.unity3d.com/Manual/MobileOptimizationPracticalScriptingOptimizations.html)  => [Minimise the impact of garbage collection](https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-scripts-unity-games)
 - Every time an object is created, memory is allocated. Very often in code, you are creating objects without even knowing it.
	- `Debug.Log("boo" + "hoo");` creates an object. Use `System.String.Empty` instead of `""` when dealing with lots of strings.
	- Immediate Mode GUI (UnityGUI) is slow and should not be used at any time when performance is an issue.
	- Difference between class and struct:
Classes are objects and behave as references. If Foo is a class and

``` javascript
     Foo foo = new Foo();
     MyFunction(foo);
```

then MyFunction will receive a reference to the original Foo object that was allocated on the heap. Any changes to foo inside MyFunction will be visible anywhere foo is referenced.

Classes are data and behave as such. If Foo is a struct and

``` javascript
     Foo foo = new Foo();
     MyFunction(foo); 
```

then MyFunction will receive a copy of foo. foo is never allocated on the heap and never garbage collected. If MyFunction modifies it’s copy of foo, the other foo is unaffected.
	- Objects which stick around for a long time should be classes, and objects which are ephemeral should be structs. Vector3 is probably the most famous struct. If it were a class, everything would be a lot slower.

### 9. [Only call functions when they are necessary.](https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-scripts-unity-games) For example; calling functions for a shot that is not being played, costs extra performance when it doesn't do anything

### 10. [Writing efficient code](https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-scripts-unity-games)
 - Move code out of loops when possible. For example: In the following simple example, our code iterates through the loop every time Update() is called, regardless of whether the condition is met.

``` javascript
     void Update()
     {
         for (int i = 0; i < myArray.Length; i++)
         {
             if (exampleBool)
             {
                 ExampleFunction(myArray[i]);
             }
         }
     }
```
With a simple change, the code iterates through the loop only if the condition is met.

``` javascript
     void Update()
     {
         if (exampleBool)
         {
             for (int i = 0; i < myArray.Length; i++)
             {
                 ExampleFunction(myArray[i]);
             }
         }
     }
```

 - Consider whether code must run every frame => Only run code when things change
 - Use caching. For example using GetComponent() (even better not to use this function, but the way of working might be useful):

This code works, but it is inefficient due to the repeated GetComponent() call.

``` javascript
     void Update()
     {
         Renderer myRenderer = GetComponent<Renderer>();
         ExampleFunction(myRenderer);
     }
```

The following code calls GetComponent() only once, as the result of the function is cached. The cached result can be reused in Update() without any further calls to GetComponent().

``` javascript
     private Renderer myRenderer;

     void Start()
     {
         myRenderer = GetComponent<Renderer>();
     }

     void Update()
     {
         ExampleFunction(myRenderer);
     }
```

 - Use object pooling => It's usually more costly to instantiate and destroy an object than it is to deactivate and reactivate it

### 11. [Running code only when it needs to run](https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-scripts-unity-games)
 - Culling:
Only show visuals when the viewer is able to see it. 

In the following simplified example code, we have an example of a patrolling enemy. Every time Update() is called, the script controlling this enemy calls two example functions: one related to moving the enemy, one related to its visual state.

``` javascript
     void Update()
     {
         UpdateTransformPosition();
         UpdateAnimations();
     }
```

In the following code, we now check whether the enemy's renderer is within the frustum of any camera. The code related to the enemy's visual state runs only if the enemy is visible.

``` javascript
     private Renderer myRenderer;

     void Start()
     {
         myRenderer = GetComponent<Renderer>();
     }

     void Update()
     {
         UpdateTransformPosition();

         if (myRenderer.isVisible)
         {
             UpateAnimations();
         }
     }
```

Disabling code when things are not seen by the player can be achieved in a few ways.

### sources:
* https://forum.unity.com/threads/general-performance-optimization-tips-for-unity.386338/
* https://docs.unity3d.com/Manual/MobileOptimizationPracticalScriptingOptimizations.html
* https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-scripts-unity-games