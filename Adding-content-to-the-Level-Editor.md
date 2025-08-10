Adding content to the Level Editor has been made as easy as possible, but depending on what exactly you are adding, still may require work.

A lot of helpful utility methods, some of which may end up doing all the work for you, are in the static classes EditorInterface and EditorInterfaceModes.

If you decide to not use these methods, you can still add directly to the editor's dictionaries in LevelStudioPlugin.Instance. But note that a lot of editor objects need the EditorRendererContainer and EditorDeletableObject components, and usually are on the LevelStudioPlugin.editorInteractableLayer layer.

Note that when adding stuff to the editor, the key **must** be the same as the one you used for the loader!

# Doors
Adding doors to the editor is done through `AddDoor<T>(string key, DoorIngameStatus ingameState, Material mask, Material[] sideMaterials = null) where T : DoorDisplay` method in EditorInterface, where T is a DoorDisplay type. This method creates a basic double sided quad prefab with the appropriate offset and the specified materials.

An important thing to mention is DoorIngameStatus. DoorIngameStatus is an enum that determines how the level editor decides to handle the door when compiling.

If it's DoorIngameStatus.AlwaysDoor, it will always be compiled to a door, being assigned to the connected rooms .doors lists and automatically carving a hole in the wall when placed.

If it's DoorIngameStatus.AlwaysObject, it will always be compiled to a tile based object, which does not get assigned to any rooms .doors lists.

And finally, if it's DoorIngameStatus.Smart, it will be compiled to a door if it's connected to a non-hall room, otherwise it'll be a tile based object. Note that if you use this mode, you must add your door to both LevelLoaderPlugin.Instance.doorPrefabs and LevelLoaderPlugin.Instance.tileBasedObjectPrefabs

# Windows
Adding windows to the editor is done through the `AddWindow<T>(string key, Material mask, Material[] sideMaterials = null) where T : DoorDisplay` method in EditorInterface. This method creates a basic double sided quad prefab with the appropiate offset and specified materials.

# Exits
Adding exits to the editor is done through the `AddExit(string key, Elevator prefab)` method. You can alternatively do it through `AddExit(string key, GameObject visual)` if you wish to set up the prefab yourself.

# Basic Objects
Adding basic objects to the editor has multiple methods of doing so which will be listed below. To learn more about each one, check its corresponding xml summary in Visual Studio.

Note that depending on your object, you may wish to further tweak it to display correctly in the editor.

* `AddObjectVisual(string key, GameObject obj, bool useRegularColliderAsEditorHitbox)`
* `AddObjectVisualWithCustomBoxCollider(string key, GameObject obj, Vector3 size, Vector3 center)`
* `AddObjectVisualWithCustomSphereCollider(string key, GameObject obj, float radius, Vector3 center)`
* `AddObjectVisualWithCustomCapsuleCollider(string key, GameObject obj, float radius, float height, int direction, Vector3 center)`
* `AddObjectVisualWithMeshCollider(string key, GameObject obj, bool convex)`