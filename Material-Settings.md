Coherence provides a number of settings to map Blender materials to Unity materials automatically. When a mesh is synced from Blender, the associated materials are mapped using the settings shown below:

![Material Settings UI](https://i.imgur.com/CmzNmW8.png)

The **Material Overrides** list is a direct one-to-one mapping between a named material in Blender and a Unity material asset. You can use the +/- buttons to add and remove mappings from this list. 

If a Blender material is not in the overrides list then Coherence will use Unity's [Resources.Load()](https://docs.unity3d.com/ScriptReference/Resources.Load.html) to find a match in the Resources directory. The **Resources Path** setting designates a subdirectory to search for materials. For example: by setting it to `Blender/Mats` and using a material named `Diffuse`, Unity will search for `Resources/Blender/Mats/Diffuse.mat`. 

If Coherence fails to find a match in either the overrides or resources path, then the **Default Material** will be applied. 