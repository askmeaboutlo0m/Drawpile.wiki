This page tries to list the interesting stuff that changed since Drawpile 2.1. If you've been using Drawpile before, it should help get you up to speed with what's new and different.

Work in progress.

## Compatibility

Drawpile 2.2 is compatible with Drawpile 2.1 *servers*, so you can host sessions in the same places as you're used to. *Clients* can't be mixed though, so you can't join a 2.1 session with 2.2 or vice-versa.

Drawpile 2.2 saves its configuration in a different place than 2.1, so you can use both without them interfering with each other.

## Performance

It takes advantage of multiple CPU cores, so it should run as well as save and load files faster than 2.1 did.

## No More Blending Artifacts

The color channels now have more bits, making them more accurate. That means they don't create weird artifacts anymore when blending or dealing with low opacity.

![image](https://user-images.githubusercontent.com/13625824/218276686-b843fc55-f63b-44ce-8223-3bb992b15956.png)

## Theme

We now use the same theme on all platforms by default that's based on Krita's dark theme. It now doesn't look like it's straight out of 1995 on Windows anymore. You can still get the old theme (and several new ones!) in Edit > Preferences.

![image](https://user-images.githubusercontent.com/13625824/218250874-26d1a46c-5b76-458a-9662-fdfc8c1ff5d1.png)

## Layouts

There's a new dialog in View > Layouts... where you can save and restore dock layouts. It provides several sensible defaults taken from other drawing programs and some Drawpile users. The default layout has also been reworked to fit better on small screens.

![image](https://user-images.githubusercontent.com/13625824/218250832-0e77441b-c622-4cae-afa1-93db3eab0263.png)

## Docks

The Docks have been reworked in various ways:

* Docks no longer resize themselves randomly when you hit <kbd>Tab</kbd> to hide and unhide them.
* They have been redesigned so that they make better use of their space and can be made smaller than before.
* The color dock with its three inner tabs has been split into three separate docks that can be arranged freely.
* You can hold <kbd>Shift</kbd> to hide the controls at the top of the dockers so that you can drag them around (if you find that annoying, it can be turned off by unchecking View > Docks > Hold Shift to Arrange.)
* You can make dockers floating-only by right-clicking at their top bar and turning off Dockable by Dragging.

## Tablet-Friendly Controls

Sliders have been replaced with Krita's tablet-friendly versions. You can use your pen to click into them to change their position instead of having to catch them by their handle. You can edit the number directly either by clicking on them and starting to type or by right-clicking into them.

![image](https://user-images.githubusercontent.com/13625824/218250939-6cb237ae-a2e7-4872-b9ea-d0e5db647ead.png)

## Layer Folders

Folders, also known as Group Layers, are now supported. They work mostly like you'd expect from other programs.

Inside groups, blend modes other than Normal will automatically preserve alpha. If you're used to Krita, it's like enabling the `α` toggle on a layer. If you're used to SAI, it's like clipping groups. If you're used to other programs, it's a kind of masking. If you still don't know what this is: if you put your flat colors and shading layers into the same folder, the shading won't spill outside of where the flat colors are.

![image](https://user-images.githubusercontent.com/13625824/218278795-14c53927-9ddb-4324-b9dd-1751fb7c0122.png)

## MyPaint Brushes

Drawpile 2.2 supports MyPaint brushes, which are significantly more featureful than the classic Drawpile brushes. Among others, they also bring proper smudge, blur and blend brushes. And they have a "proper" stabilizer that can stabilize harder than Drawpile's own input smoothing can. You can also import more MyPaint brushes into Drawpile, either your own creations or from brush packs available on the web.

![image](https://user-images.githubusercontent.com/13625824/218277925-58d7e4d5-d692-4f7e-880c-5376435e7da8.png)

## More Blend Modes

With favorites such as Screen, Overlay, Hard Light, Soft Light, Linear Burn, Linear Light, Hue, Saturation, Luminosity, Color and Erase.

## Reworked Canvas Shortcuts

You can now freely assign stuff like zoom, pan or brush resize to different shortcuts, rather than having a fixed set of options.

There's some new defaults here too. You no longer have to hold <kbd>Ctrl</kbd> to zoom, just scrolling is enough. You can change your brush size by holding <kbd>Shift</kbd>, putting the pen down and moving it left and right (<kbd>Shift</kbd> plus middle click and moving up and down still works though.)

If you're used to software where right-click is the color picker, you can set that here too now. Or, if you're used to Paint Tool SAI where zoom by scroll is inverted, that's a possible option too.

![image](https://user-images.githubusercontent.com/13625824/218277818-d9e5b80d-d22f-4c81-b96b-61460a1c390b.png)

## Animation Timeline

There's a proper manual timeline now, where you can freely assign which layers should be visible on each frame, rather than being restricted to each layer being a frame.

![image](https://user-images.githubusercontent.com/13625824/218278921-c4e38b3f-f7dd-4a98-af59-dfacd484f716.png)

## Proper Onion Skin Settings

There's a proper onion skins docker now, which lets you adjust the opacity of every skin as well as the colors of the frames above and below. To turn on onion skin view mode, use View > Layer View Mode > Onion Skin (or hit <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd>.)

![image](https://user-images.githubusercontent.com/13625824/218277251-2e69110c-42ff-49b4-bc8c-532f668370df.png)

## Fill Tool Smoothing

The flood fill tool now has a Feather slider, which blurs the filled shape, rather than leaving it all pixely.

![image](https://user-images.githubusercontent.com/13625824/218277617-a02b80f1-8a8d-4014-9ccb-845a3983e680.png)

## Improved Color Picker

The color picker now has a size option, letting you pick the average color in an area instead of just a single pixel.

## Local Canvas Backgrounds

You can now change the canvas background for yourself if you don't like the one the session is using. This is useful when the session background is a blinding white and you want to bring it down to a reasonable gray for yourself. Or vice-versa.

![image](https://user-images.githubusercontent.com/13625824/218276851-9b7aa3a0-ea5b-439d-a889-d584e4e6e40c.png)

## Improved Brush Size Scaling

Hitting <kbd>[</kbd> and <kbd>]</kbd> now changes the brush size exponentially, rather than at a fixed amount, so that you don't have to mash the button so much at larger sizes.