# URDF/Unity Conversion

A keystone requirement of Project Neptune is to be able to convert [URDF](URDF) files to a Unity game object, and visa versa.  The conversion functionality will exist as a modular library decoupled from Project Neptune.

## Background

Recommended reading:
* [URDF Overview](URDF)
* http://wiki.ros.org/urdf/XML
* [Using Xacro to Clean Up a URDF File](http://wiki.ros.org/urdf/Tutorials/Using%20Xacro%20to%20Clean%20Up%20a%20URDF%20File)

### High-Level Requirements
* Parse URDF XML, including Xacro elements and mesh specifications
* Create Unity GameObject matching URDF specifications
* Create URDF matching Unity GameObject mechanics

### Design Considerations
* The URDF specification is an XML tree
* Conversion both ways needs to be supported
* URDF properties cannot be maintained by a GameObject

### Out Of Scope
* Using Xacros when converting a GameObject to URDF

## Proposed Architecture

[[images/URDF Conversion - Package Architecture.png]]

### Models
Each type of URDF XML element with have a model class storing its attributes and model objects representing its sub elements.  Additionally, models will also be able to validate that required elements are included.  Following the XML tree structure, model objects will have properties that are references to model objects for XML sub-elements.  For example:

```csharp
class Robot
{
    // Dictionaries of link/joint names and their respective model objects.
    public Dictionary<String, UrdfLink> Links { get; set; };
    public Dictionary<String, UrdfJoint> Joints { get; set; };
}
```

### Parsing from XML
The URDF file will be parsed using C#.NET's XML library.

```csharp
using System.Xml;
```

The following interface will be defined for parsing implementations:

```csharp
interface Parser<T>
{
    <T> parse(XmlNode input); 
}
```

The result of parsing a URDF file will be a `Robot` model object that contains references to its URDF `Link` and `Joint` model objects, which respectively include references to additional URDF model objects.

#### Xacro
A Xacro file is URDF that contains Xacro (XML Macro) elements that define reusable constants and reusable XML blocks.  A Xacro file will be parsed into a pure URDF file with Xacro properties and macros injected.  Then, the resulting URDF file can be parsed into usable model objects.

To support Xacros, the ROS Xacro python package is used to convert Xacro files to URDF files.

```csharp
interface XacroManager
{
    Robot GetRobotFromFile(String filepath);
}
```

```csharp
public class PythonBackedXacroManagerImpl
{
    // ...
}
```

### Converting to Unity

Currently, the database utility sub-project must be used to convert the URDF `Robot` model to a Unity game object.

### Generating URDF

Each URDF model object overrides its `ToString()` method to return the string representation of the object as URDF XML.
