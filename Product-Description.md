## 2.1 Product Perspective

In a world where technology is always advancing, robots are used to do more work.
Robots are used more and more to automate and simplify tasks, and raise the bars for accessibility and worker safety.  As industry and researchers expand how they use robots, they have expanding options for customizing how their robots are built.

A company like Clearpath Robotics sells different base robot models and has a voluminous catalogue of sensors that can be added to the base model.

Project Neptune is a web application that aims to make it easier for customers to configure their robot orders and minimize the time needed for sales teams to understand customer needs.  Instead of explaining what they need to Clearpath, they can show Clearpath what they want.

Using the web app, they can select a base model and place the sensors they need on the robot.
Then, their configuration is output as a Universal Robot Description File (URDF) that Clearpath can use as a starting point to fulfill the order.

Project Neptune consists of three sub-projects:

* Neptune Client: A stand-alone web app that can also be embedded in Clearpath's web pages
* Database Utility: A tool for maintaining the database of available robots and sensor
* URDF To Unity: A class library that converts URDF files to Unity game objects

### 2.1.1 System Interfaces

Project Neptune will be hosted on an Amazon Web Services (AWS) server.  The Neptune Client and database utility are built using the Unity game engine.

### 2.1.2 User Interfaces

#### Neptune Client

[[images/RobotBuilderMockups_ChooseYourRobot.png]]
[[images/RobotBuilderMockups_MainGUI.png]]

#### Database Utility

[[images/DB_mock-up.png]]

### 2.1.3 Hardware Interfaces

Project Neptune does not interact with any hardware components.

### 2.1.4 Software Interfaces

Project Neptune uses the Unity game engine's software libraries for its UI functionality.  For logging, Project Neptune uses NLog.

### 2.1.5 Communication Interfaces

Project Neptune supports the URDF specification to input and output robot configurations.

### 2.1.6 Memory Constraints

Project Neptune must operate within the 4GB of memory that its server has.

### 2.1.7 Operations

Project Neptune includes three modes of operation:

* Robotic configuration via the Neptune Client
* Robotic configuration tutorial via the Neptune Client
* Database maintenance via the database utility

### 2.1.8 Site Adaptation Requirements

The owner of Project Neptune must provide URDF files to the database utility that will generate UI components required for the Neptune Client.

## 2.2 Product Functions

Project Neptune consists of three sub-projects:

* Neptune Client: A stand-alone web app that can also be embedded in Clearpath's web pages
* Database Utility: A tool for maintaining the database of available robots and sensor
* URDF To Unity: A class library that converts URDF files to Unity game objects

### 2.2.1 Neptune Client

The Neptune Client provides a drag & drop interface that allows the user to select a base robot model, add robotic sensors to the base robot, position sensors' positions and orientations via dragging and dropping their `XYZ` and `RPY` handles, create bridges by dragging a sensor sufficiently upward, create custom payloads to represent sensors not in the database, and output the custom configuration as a URDF file.

#### Use Case Diagram

[[images/Main UC.png]]

#### Use Case: Configuring a robot

**Main Flow:**

0. User selects a base robot
0. The selected base robot is rendered in the workspace
0. User chooses a sensor and drags it to the base robot in the workspace
0. User moves the sensor to position and rotate it to where they want it
<br/>a. User can add another sensor
<br/>b. User can submit their configuration to generate a URDF file

**Exception Cases:**

0. User selects a sensor missing a Unity game object to render
<br/>a. Render a primitive cube to represent the sensor

#### Use Case: Manipulating a sensor on the base robot

**Main Flow:**

0. User selects a sensor on the base robot
<br/>a. User selects a sensor within the workspace
<br/>b. User selects a sensor in the current configuration panel
0. User repositions the sensor by dragging its `X`, `Y`, `Z` positioning handles
<br/>a. User creates a bridge by dragging the the sensor up by it's `Z` positioning handle
0. User reorients the sensor by dragging its `R`, `P`, `Y` rotating handles
<br/>a. User can delete a sensor from their configuration
<br/>b. User can add another sensor
<br/>c. User can submit their configuration to generate a URDF file

**Exception Cases:**

0. User positions sensor off of the base robot
<br/>a. The exported URDF file includes the sensor as a link with a notably large offset

#### Use Case: Creating a custom sensor payload

0. User selects option to create custom sensor
0. User specifies its name, colour, dimensions
0. User selects the created sensor from the sensor list and drags it onto the robot in the workspace
0. User manipulates the custom sensor's position and orientation the same way as a predefined sensor

**Exception Cases:**

0. User tries to create a custom sensor with missing dimensions
<br/>a. Missing dimensions are highlighted in red
<br/>b. User cannot proceed to create custom sensor until all dimensions are provided

### 2.2.2 Database Utility

The database utility provides a GUI that allows users to view, add and edit sensors in the database, including the sesnors' name, details and visual rendering from URDF or mesh.

[[images/UC_DB.jpg]]

#### Use Case: Adding a new sensor to the database

0. User launches the DB utility application
0. User selects "Create new sensor" option
0. User specifies its name, type, URDF or mesh definition file
0. User selects "Create"
<br/>a. User selects newly created sensor from sensor list to verify details entered correctly and view the sensor rendering

**Exception Cases:**

0. If the database cannot be connected to:
<br/>a. The database utility will not launch
0. If a a URDF file cannot be read:
<br/>a. A generic primitive object is rendered for the sensor

### 2.2.3 URDF to Unity Class Library

The URDF to Unity class library provides an interface to read URDF or Xacro files and store a robot's definition as a model object that can be used to render the robot or sensor in Unity, as well as add new sensors to the model and generate the model's up-to-date URDF file.

[[images/UC_URDF.jpg]]

#### Use Case: Converting URDF to a model object

0. User imports the UrdfToUnity class library
0. User calls FileManager#GetRobotFromFile(), providing the filepath to the URDF or Xacro file
0. User gets the returned `Robot` model object representing the URDF file
<br/>a. User can use `Robot` to create Unity game object via DB utility
<br/>b. User can add additional sensors to the `Robot`
<br/>c. User can generate a URDF file for the `Robot`

**Exception Cases:**

0. If the URDF is malformed:
<br/>a. Default values are used for parsed optional properties
<br/>b. `null` is returned instead of a Robot object if required property cannot be parsed
<br/>c. Warning messages are logged
0. If a a URDF file cannot be read:
<br/>a. An error message is logged

## 2.3 User Characteristics

Project Neptune's users are expected to be university educated, have familiarity with and work experience in the robotics industry, and understand how a robot can include various sensors.

## 2.4 Constraints

Project Neptune must not expose confidential proprietary data, such as robot/sensor pricing.

The user-facing web application must not risk crashing a user's browser, and must have error-handling so that the web app itself doesn't crash.

## 2.5 Assumptions and Dependencies

Project Neptune requires URDF files and mesh files (if applicable) for all robots and sensors included in the database and web app.

## 2.6 Apportioning of Requirements

At this time, the database utility will not include file drag & drop or file upload functionality as originally planned.

A usage tutorial and help information for the Neptune Client will be delayed until a later version when UI mock-ups are provided.

Parsing URDF files containing Xacro will not be implemented due to the complexity of Xacro and because there already exists a functional tool in ROS to convert Xacro files to pure URDF files.

## 2.7 Software System Attributes

Project Neptune must include documentation for usage of its sub-projects.

### 2.7.1 Reliability

The Neptune Client must handle and recover from fatal errors that would otherwise cause the web app to crash.

### 2.7.2 Availability

The Neptune Client must be externally accessible from the AWS server it's hosted on.

### 2.7.3 Serviceability

The Neptune Client will include a tutorial to teach users how to use the web app, as well as a help feature to instruct the user on how to use the web app.

### 2.7.4 Usability

The Neptune Client must be intuitive to use with the basic usage UI features being obvious to the user.  The user should immediately be able to get started by choosing a robot base, then adding sensors to the robot, and finally submitting their configuration to generate a URDF file.

### 2.7.5 Installability

The Neptune Client must require minimal effort to embed into a web page.

