Using UniTween is quite simple once you understand the basics. Creating animations (or _tweens_) with UniTween is about ordering "instructions" inside a component (or MonoBehaviour) called UniTween Sequence. These instructions are:

* **Operation**: Should this be executed after the last operation (Append) or at the same time (Join)?
* **TweenData**: The kind of animation/tween you want to make and how it will be presented (values like duration, easing, etc.)
* **Component**: The target of the tween, such as the Transform of a GameObject, the Camera of the scene, and many others.

Having that in mind, let's have some fun! To create your first tween using UniTween, follow the steps below:

1. Right-click a folder in your project and create a TweenData with the type that corresponds to the component you want to tween.
2. Edit the TweenData file to change what will happen to the component.
3. Add a UniTween Sequence component to a GameObject.
4. Click on the '+' button to create a new element inside the Sequence and then select the operation you want (For this example, try the Append operation).
5. Drag the TweenData you want to use into the Sequence's element.
6. Drag the component/GameObject you want to manipulate as well.
7. Go back to step 4 if you want to add more tweens to this Sequence.
8. To play the Sequence, change the settings of the UniTween Sequence to play it on Start or Enable. You can also call it using the Play() or Play(string id) methods via Script.
9. OPTIONAL: You can set the other options such as loops and timescale on the UniTween Sequence settings.
10. OPTIONAL: You can also manage all Sequences in your scene using the Sequence Explorer (Tools/UniTween/Sequence Explorer)

Check the [Examples folder](https://github.com/sampaiodias/UniTween/tree/master/Examples) to find more information about how to use UniTween.

For more information about specific tweens and how to use them, [check the TweenData Documentation](https://github.com/sampaiodias/UniTween/wiki/TweenData-Documentation).