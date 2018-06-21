There are many things you can do with UniTween. In fact, there are dozens of different TweenDatas and hundreds of possible commands! Below you will find what every command does.

* [AudioMixer](#audiomixer)
* [AudioSource](#audiosource)
* [Camera](#camera)
* [CanvasGroup](#canvasgroup)
* [Graphic](#graphic)
* [Image](#image)
* [LayoutElement](#layoutelement)
* [Light](#light)
* [LineRenderer](#linerenderer)
* [MeshRenderer (Material)](#meshrenderer)
* [Outline](#outline)
* [RectTransform](#recttransform)
* [Rigidbody](#rigidbody)
* [Rigidbody2D](#rigidbody2d)
* [ScrollRect](#scrollrect)
* [Slider](#slider)
* [SpriteRenderer](#spriterenderer)
* [Text](#text)
* [TrailRenderer](#trailrenderer)
* [Transform](#transform)
* [PostProcessVolume](#postprocessvolume) ([Extension](https://github.com/sampaiodias/UniTween/wiki/Extensions))
* [TextMeshPro](#textmeshpro) ([Extension](https://github.com/sampaiodias/UniTween/wiki/Extensions))
* [TextMeshProUGUI](#textmeshprougui) ([Extension](https://github.com/sampaiodias/UniTween/wiki/Extensions))

_NOTE: The information about the commands below (except from TextMeshPro, TextMeshProUGUI and PostProcessVolume) is from [DOTween's official documentation](http://dotween.demigiant.com/documentation.php), as UniTween is based upon it to run. Check it out for more information on their parameters and other technical stuff._

## AudioMixer
* **SetFloat**: Tweens an AudioMixer's exposed float to the given value. 
Note that you need to manually expose a float in an AudioMixerGroup in order to be able to tween it from an AudioMixer.
## AudioSource
* **Fade**: Tweens an AudioSource's volume to the given value.
* **Pitch**: Tweens an AudioSource's pitch to the given value.
## Camera
## CanvasGroup
## Graphic
## Image
## LayoutElement
## Light
* **Color**: Changes the light's color to the given one
* **Intensity**: Changes the light's intensity to the given one
* **ShadowStrength**: Changes the light's shadowStrength to the given one
* **BlendableColor**: Tweens the target's color to the given value, in a way that allows other BlendableColor tweens to work together on the same target, instead than fight each other as multiple Color would do.
## LineRenderer
## MeshRenderer
## Outline
## RectTransform
## Rigidbody
## Rigidbody2D
## ScrollRect
## Slider
## SpriteRenderer
## Text
## TrailRenderer
## Transform
## PostProcessVolume
## TextMeshPro
## TextMeshProUGUI