This is the new and recommended way to play 360 video's in Unity. The main advantage over the HPV node (working method in a [previous project](https://github.com/ImmersiveStorytelling/DocumentationMasterclass/wiki)) is not having to convert the video's into the large hpv format. The main disadvantage is the lack of a 'play in reverse' button. So if it's necessary, you will need to reverse the video with a video editor of choice, or use a plugin from the Asset Store.

To add the VideoPlayer in Unity following steps are needed:
1. in the Unity gui  `GameObject >> Video >> Video Player`
2. create a Render Texture `Assets >> Create >> Render Texture`
3. set the size of this Texture to the size of your video 
4. create a new Material `Assets >> Create >> Material`
5. drag and drop the created Render Rexture into the Texture field of the newly created Material
6. last you should assign this Material as the Skybox Material `Window >> Lighting >> Settings`

The shader of the Video Material should be set to Skybox/panoramic.

Now you can create a script attached to the camerarig. This script should have a public variable of the type VideoPlayer so you can drag the video player into it. 

Inside this script you can now control the VideoPlayer with the [Unity Video Player scripting API](https://docs.unity3d.com/ScriptReference/Video.VideoPlayer.html)

example the startVideo function 
``` javascript
private void startVideo(int num)
{
    vPlayer.url = "Assets/" + num.ToString() + ".MP4";
    vPlayer.Play();
}
```