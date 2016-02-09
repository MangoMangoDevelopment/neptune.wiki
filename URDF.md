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

Reading the following tutorials is recommended:
* [Building a Visual Robot Model with URDF from Scratch](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Visual%20Robot%20Model%20with%20URDF%20from%20Scratch)
* [Building a Movable Robot Model with URDF](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Movable%20Robot%20Model%20with%20URDF)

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
A link may include an <**visual**> element that must include a <**geometry**> element and optionally, <**origin**> and <**material**> elements.

#### Geometry
A link's <**geometry**> element specifies the link's shape by including one of the following elements:

* <**box**>, specifying the box's size by each of its three side lengths
* <**cylinder**>, specifying the cylinder's size by its radius and height
* <**sphere**>, specifying the sphere's size my its radius
* <**mesh**>, specifying a filename of a trimesh element, and an optional scale that scales the mesh's axis-aligned-bounding-box

#### Origin
TODO

#### Material
TODO

#### Example
   <visual>
     <origin xyz="0 0 0" rpy="0 0 0" />
     <geometry>
       <box size="1 1 1" />
     </geometry>
     <material name="Cyan">
       <color rgba="0 1.0 1.0 1.0"/>
     </material>
   </visual>

### Moving
#### Types of Joints
URDF specifies six different types of joints that each allow different types of movement within the six degrees of freedom.

* **fixed**: No movement (and technically not a joint because it can't move)
* **revolute**: Rotational movement around an axis with a specified limited range
* **continuous**: Rotational movement along an axis with no upper/lower limits of rotation
* **prismatic**: Translational movement along an axis
* **planar**: Translational movement in two dimensions along a plane
* **floating**: Unconstrained movement in three dimensions


