Using UniTween is quite simple once you understand the basics. To start using it, follow the steps below:

1. Right-click a folder in your project and create a TweenData with the type that corresponds to the component you want to tween.
2. Edit the TweenData file to change what will happen to the component
3. Add a UniTween Sequence component to a GameObject
4. Click on the '+' button and select the operation you want (Append, Join, AppendInterval or AppendCallback).
5. Drag the TweenData you want to use
6. Drag the component/GameObject you want to manipulate
7. Go back to step 4 if you want to add more tweens to this Sequence.
8. To play the Sequence, change settings of the UniTween Sequence to play it on Start or Enable. Via script you can call it using the Play() or Play(string id) methods.
9. OPTIONAL: You can set the other options such as loops and time scale on the UniTween Sequence settings.
10. OPTIONAL: You can also manage all Sequences in your scene using the Sequence Explorer (Tools/UniTween/Sequence Explorer)

Check the [Examples folder](https://github.com/sampaiodias/UniTween/tree/master/Examples) to find more information about how to use UniTween.

For more information about specific tweens and how to use them, [please refer to DOTween's official documentation](http://dotween.demigiant.com/documentation.php).