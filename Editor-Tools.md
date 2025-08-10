# What is a tool?
A tool is a class that inherits from the EditorTool class. A tool is anything you can take out of the tool box and use in the editor.

A tool also requires an id, this id is saved into the file so the tool can easily be referenced. It also by default is used to create the title and description localization keys.

In general, when working with a tool, you will have to refer to EditorController.Instance to get most things done, such as adding IEditorVisuals or adding content to EditorController.Instance.levelData

# Tool bases
There are two built in abstract classes or "tool bases" that inherit from EditorTool that you can use to avoid re-implementing basic logic, assuming you don't need anything extra.

## PointTool
The functionality of this tool base is simple. Click on a cell, then it will "place" something. This base is used by lights and basic objects without rotation.

All you need to do to is implement TryPlace.

There is also ValidLocation, which is checked before TryPlace is called.

## PlaceAndRotateTool
The functionality of this tool base is simple. Click on a cell, then select a rotation, which will then place something. This base is used by windows, doors, and more.

When you inherit from this tool, all you need to do is implement TryPlace. Note that "place" here can be anything you want.

There is also ValidLocation, which is used to determine if a tool should enter the rotation selection phase when a cell is clicked. 