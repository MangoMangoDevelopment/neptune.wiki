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
### 2.2.2 Database Utility
### 2.2.3 URDF to Unity Class Library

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

