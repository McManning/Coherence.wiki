# Installation

For the latest (master) version download artifacts [from the most recent Build Packages job](https://github.com/McManning/Coherence/actions?query=workflow%3A%22Build+Packages%22).

## Install Blender Addon

Go to *Edit > Preferences > Add-ons* and click *Install*. Find the blender-addon.zip you downloaded and install.

After installation make sure it's selected in the Add-ons UI.

![Blender Add-ons UI](https://i.imgur.com/WHm2sLy.png)

If installation is successful, you should have a new Render Engine available under *Render Properties* in the Properties Panel:

![Render Properties UI](https://i.imgur.com/FV1a838.png)

## Install Unity Package

Unzip the unity-package.zip you downloaded.

Go to *Window > Package Manager > + > Add package from disk* and select the package you just unzipped.

![Unity Package Manager](https://i.imgur.com/YlppceL.png)

After installing the package, you can access the Coherence Settings window via *Window > Coherence*

![Coherence Settings Window](https://i.imgur.com/LrMRiWc.png)

## Enable Unsafe Mode

Coherence uses a number of low level features in C# for interoperability with Blender so you will need to enable unsafe code for your Unity project.

In *File > Project Settings* go to the Player settings and enable `Allow 'unsafe' Code`:

![Unity Project Settings Window](https://i.imgur.com/w0KuaUq.png)

# Starting Coherence

After installing into both Unity and Blender, you will need to "start" both ends to open a channel for communication. 

In Unity - this is done by clicking *Start* in the Coherence Settings window.

![Start Coherence in Unity](https://i.imgur.com/iuSVJpE.png)

In Blender - you need to select the Coherence render engine in *Render Properties* and then click the *Start* button:

![Start Coherence in Blender](https://i.imgur.com/xsc4Jky.png)

The render from Unity will only work when you are using either the Material Preview or Render Preview of your viewport. Click on either of these to activate the render engine:

![Viewport Shading UI](https://i.imgur.com/o1ex6nE.png)

If everything works as intended, you should see the Unity scene, including your objects, synced up into the Blender viewport:

![Blender Viewport Render](https://i.imgur.com/78fkHIA.png)



