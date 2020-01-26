# Version 1.1.1
* Project updated for Unity 2018.4. Support for 2019.3+ is coming later.
* Fixed the Help URL for UniTween Sequence
* Improved documentation for UniTweenObject class

# Version 1.1.0
* Added a new window: Runtime Helper! This new tool provides some really cool features that are not easily possible with the Sequence Explorer's UI. Both have their advantages, so keep them close to you.
![RuntimeHelper](https://i.imgur.com/xcFfZZA.png)

# Version 1.0.0
* UniTween finally reached a stage where the public API is now defined as stable! Changes that break compatibility will now only be made on version 2.0.0. For more information, [click here](https://github.com/sampaiodias/UniTween/wiki/Semantic-Versioning-and-Old-Versions).
* UniTween now requires Odin version 2.0. If you're using Odin 1.0.6.x, update it to the latest version (if possible) or use UniTween 0.6.1 instead. (_Note: this change was also made thinking on new possibilities the new version of Odin can bring to UniTween in the future_).
* Added new methods to UniTween Sequence to interact with it via ID (play, pause, play backwards, resume, rewind, kill). Both static and non-static versions are available.
* Updated Sequence Explorer code to match the new Odin 2.0.0 API.

# Version 0.6.1
* UniTween Sequences are now more resilient to human errors (null references).

# Version 0.6.0
* **This version brings significant changes to the internal structure of UniTween. As a result, upgrading from an older version to version 0.6.0 is NOT POSSIBLE! Only use this version for new projects! This version's API is most likely going to be defined as the 1.0.0 official API, so hopefully no more changes that break compatibility will be added for a very long time.**
* You can now tween multiple components on the same element of an UniTween Sequence.
* Right-clicking a GameObject in the Hierarchy now shows an option to create an UniTween Sequence! It will automatically create an empty GameObject (with the UniTween Sequence component) as a child of the selected GameObject.
* UniTween scripts are now organized into namespaces!
* Added a public GetTween method for all TweenDatas, allowing programmers to get the Tween directly from the TweenData file (useful for some really specific cases).
* Release packages now imports UniTween inside the _Assets/Plugins_ directory instead of _Assets_. This change is merely to follow how most Unity plugins are organized.

# Version 0.5.0
* UniTween now uses Semantic Versioning! For more information, [click here](https://github.com/sampaiodias/UniTween/wiki/Semantic-Versioning-and-Old-Versions).
* Added new TweenData for Particle System (Experimental, but stable and complete enough to be used already).
* Added new methods to UniTween Sequence: PlayAll, PlayBackwardsAll, ResumeAll, PauseAll, RewindAll, KillAll, PlayDelayed, PlayDelayed, PlayBackwardsDelayed, ResumeDelayed, PauseDelayed, RewindDelayed, RewindDelayed, KillDelayed.
* Added HDR color pickers for Bloom and ColorGrading.
* The TweenData for RectTransform is now properly categorized as a Canvas TweenData.

# Version 0.4.0
* Added support for Post-Processing Stack v2! All Unity effects included in the Stack are available to tween!
* Sequence Explorer now lists all objects with a UniTween Sequence, including inactive GameObjects.
* The "Select GameObject" button of Sequence Explorer now pings the GameObject on the Hierarchy window.
* Newly created TweenDatas now have a 1-second duration by default.
* Newly created TweenDatas now have an InOut AnimationCurve by default (Custom Ease is still marked as false by default).
* The TweenData folder is now divided into subfolders (separated by Extension).
* Fixed component Type not changing properly when a new TweenData gets added into a UniTween Sequence element.

# Version 0.3.0
* Added support for TextMesh Pro (works for DOTween free version)! To use it, check the [Extensions](#extensions) section.

# Version 0.2.3
* Added "Ignore Unity Time Scale" and "Update Time" options to UniTween Sequence

# Version 0.2.2
* Added a Random Variance option for AppendInterval to create intervals with random amounts.
* Added tooltips to help beginners understand the concepts of TweenData and Operations (Append, Join, etc.)
* TweenData files and UniTween Sequence components now have a link to their appropriate documentation on the web (to see it click on the blue book on the upper right corner of the inspector) 

# Version 0.2.1
* Fixed instability of Play and PlayBackwards when trying to play callbacks (UnityEvent)

# Version 0.2.0
* Added complete support for PlayBackwards, Rewind, and Resume
* Improved GUI for UniTween Sequence
* Improved documentation for the public methods of UniTween Sequence
* The GetTween(UniTween uniTween) method of UniTween Sequence is now private.

# Version 0.1.0
* Added new TweenData types: Graphic, LayoutElement, ScrollRect, Slider, TrailRenderer
* Added TimeScale support for Sequences