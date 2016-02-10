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

![URDF/Unity Conversion - Package Architecture](https://drive.google.com/file/d/0BzUy97hpovj0eFpodVc2ekp3d0U/view?usp=sharing)

### Models
Each type of URDF XML element with have a model class storing its attributes and model objects representing its sub elements.  Additionally, models will also be able to validate that required elements are included.  Following the XML tree structure, model objects will have properties that are references to model objects for XML sub-elements.  For example:

    class UrdfRobot
    {
        // Dictionaries of link/joint names and their respective model objects.
        public Dictionary<String, UrdfLink> Links { get; set; };
        public Dictionary<String, UrdfJoint> Joints { get; set; };
    }

### Parsing from XML
The URDF file will be parsed using C#.NET's XML library.

    using System.Xml;

The following interface will be defined for parsing implementations:

    interface Parser<T>
    {
        <T> parse(Stream input); 
    }

The result of parsing a URDF file will be a **UrdfRobot** model object that contains references to its **UrdfLink**s and **UrdfJoint**s, which respectively 

#### Xacro
A Xacro file is URDF that contains Xacro (XML Macro) elements that define reusable constants and reusable XML blocks.  A Xacro file will be parsed into a pure URDF file with Xacro properties and macros injected.  Then, the resulting URDF file can be parsed into usable model objects.

To support Xacros, a XacroManager class will be used to store Xacro properties and macros.

    interface XacroManager
    {
        XacroProperty GetProperty(String name);
        XacroMacro GetMacro(String name);
        void Put(String name, XacroProperty property);
        void Put(String name, XacroMacro macro);
        boolean Has(String name);
        void Clear();
    }

A **XacroParser** implementation will return a URDF file stream using a **XacroInjector** helper class:

    XacroInjector
    {
        void inject(Stream urdf, int position, XacroMacro xacro, params String[] parameters);
    }

### Converting to Unity
* Each URDF link will become a GameObject
* Each URDF joint will specify the spatial/mechanical relationship between its parent/child links' GameObjects
