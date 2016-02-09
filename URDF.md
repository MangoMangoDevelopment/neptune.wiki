# Universal Robot Definition Language (URDF)

**URDF** is an XML specification that describes a robot model within a tree structure as a list of links (nodes) and joints (edges).  Links are parts included in the robot model and joints connect two links together.

The URDF specification describes:

* Kinematic and dynamic description of the robot
* Visual representation of the robot
* Collision model of the robot

And looks like:

    <robot name="pr2">
      <link> ... </link>
      <link> ... </link>
      <link> ... </link>

      <joint>  ....  </joint>
      <joint>  ....  </joint>
      <joint>  ....  </joint>
    </robot>

## Getting Started
* Specification: http://wiki.ros.org/urdf/XML
* Tutorials: http://wiki.ros.org/urdf/Tutorials/
* Examples: http://wiki.ros.org/urdf/Examples

## URDF File Structure

### Robot element
The <[robot](http://wiki.ros.org/urdf/XML/model)> element is the root element of an URDF file containing a robot model.

Required attributes:
* **name**: The unique name of the robot model.

Optional elements:
* **link**: Specifies a link in the robot model
* **joint**: Specifies a joint connecting two links in the robot model

### Joint element
The <[joint](http://wiki.ros.org/urdf/XML/joint)> element is the edge between two <link> elements (the parent and child links).  The joint is located at the origin of the child link.

Required attributes:
* **name**: The unique name of the joint
* **type**: The type of joint (revolute, continuous, prismatic, fixed, floating, planar)

Required elements:
* <**parent**>: Parent link name
* <**child**>: Child link name
* Both <parent> and <child> elements require a **link** attribute specifying the name of its link

Optional elements:
* **origin**: Specifies the transform from the parent link to the child link.  Optional attributes (with zero vector default values) include **xyz** and **rpy**.
* **axis**:
* _See the [documentation](http://wiki.ros.org/urdf/XML/joint) for more optional elements._

### Link element

The <[link](http://wiki.ros.org/urdf/XML/link)> element describes a rigid body with an inertia, visual features and collision properties.

Required attributes:
* **name**: The unique name of the link

Required elements:
* N/A

Optional elements:
* **inertial**: The inertial properties of the link
* **visual**: The visual properties of the link, specifying its shape.
* **collision**: The collision properties of a link

### Other elements
* <**[sensor](http://wiki.ros.org/urdf/XML/sensor)**>
* <**[transmission](http://wiki.ros.org/urdf/XML/Transmission)**>
* <**[model_state](http://wiki.ros.org/urdf/XML/model_state)**>
* <**material**>

## Building a Robot
### Visuals
TODO
### Moving
TODO
