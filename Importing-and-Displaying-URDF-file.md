This wiki will outline the methods used to displaying the URDF file for the DB maintenance user.
# Overview
This will describe the process required for creating and displaying a Unity GameObject from a ROS URDF file. Currently you're required to add meshes and URDF files through the Unity editor. Our system will be able to detect when you're importing a URDF and create a corresponding Unity GameObject to represent the robot/sensor. 

# Importing Process
This process will require to extend one of Unity's classes AssetPostprocessor. Allowing us to leverage Unity's powerful importing system to automate the process of adding new sensors and robots into project Neptune. The automation of the importing process will include: creating a Unity prefab in the proper location for run-time object creation, generating a Unity GameObject from a URDF, and adding the sensor/robot into the database.

## Using OnPostprocessAllAssets 
It's important to remember this method is called after all asset processing is done. We want to use this method because it's important to have all associated meshes/objects in Unity's AssetDatabase before attempting to create the object. It's also important to remember this method is called on any asset processing is done include modification and deletion.

```csharp
using UnityEngine;
using UnityEditor;
class MyAllPostprocessor : AssetPostprocessor 
{
    static void OnPostprocessAllAssets (string[] importedAssets, string[] deletedAssets, string[] movedAssets, string[] movedFromAssetPaths) 
    {
         foreach (var str in importedAssets)
         {
             Debug.Log("Reimported Asset: " + str);
         }
     }
}
```

# Displaying the URDF file
Selected sensors/object will retrieve the generated prefab from the import process. Since there will be a large number of sensors we will need load the GameObject dynamically as we want to edit/view the sensor.

```csharp
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour {
    void Sensor_onClick() {
        GameObject go = Instantiate(Resources.Load("Prefabs/robotExample", typeof(GameObject)));
        ...
    }
}
```


# References
* http://docs.unity3d.com/ScriptReference/AssetPostprocessor.html
* http://docs.unity3d.com/ScriptReference/Resources.Load.html