# About Neptune

## Origin

In collaboration with [Clearpath Robotics](http://www.clearpathrobotics.com), Project Neptune is the capstone project of Conestoga College students Dan Forero, Brian Tran and Amber Wareham.

*Learn more about the team, [Mango Mango](https://github.com/MangoMangoDevelopment/neptune/wiki/Mango-Mango).*

## Motivation

Project Neptune enhances the customer experience of Clearpath's customers, allowing them to interactively customize the configuration of a robot with selected sensors in a visual environment.  By using this tool, the ordering process is streamlined by allowing Clearpath to understand what their customers are looking for sooner in the process.

## What is Project Neptune?

Neptune is a web application that enables users to customize a Clearpath robot configuration by adding sensors and components via a drag and drop interface.  As sensors are added, the app will update the displayed power usage, labour time and cost for the configuration.  Upon configuration, the configuration is generated as Unified Robot Description Format (URDF) that can be used to build or simulate the robot.

### Main Use Case

[[images/Main UC.png]]

## Project Scope

The Neptune project includes three subprojects:

* Neptune client
* Database maintenance tool
* URDF/Unity converter API

### Neptune Client

The Neptune client is a WebGL application built in Unity that provides the user-facing UI for configuring a robot with customized sensors.  The Neptune Client provides a drag and drop UI, extensive support for sensor position manipulation, and can also provide updated power usage, labour time and cost ratings for the configuration.  The client can also trigger the generation of a URDF file describing the customized configuration.

[[images/Neptune Client Protype.gif]]

*Preview of the Neptune client in its early stage of development.*

### DB Maintenance

In addition to the Neptune client, Project Neptune includes a second WebGL application built in Unity that serves as a utility for maintaining the centralized database of robot components and their URDF specifications.  The Neptune client uses this database to dynamically generate the list of available robot models and sensors available for configuration.

### URDF/Unity Converter

Project Neptune also includes a C# class library project that provides an API that supports converting URDF files into Unity into Unity game objects and converting Unity game objects back into URDF.  The API is decoupled from the Neptune client, allowing it to be reused for other use cases or projects that require rendering URDF files in Unity.  *[Learn more...](https://github.com/MangoMangoDevelopment/neptune/wiki/FEATURE:-URDF-Unity-Conversion)*
