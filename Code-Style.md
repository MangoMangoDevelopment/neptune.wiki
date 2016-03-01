This document outlines the code style requirements for the [URDF/Unity Converter](https://github.com/MangoMangoDevelopment/neptune/tree/master/src/URDFConverter) subproject.  In general, the project follows the MSDN .NET [Framework Design Guidelines](https://msdn.microsoft.com/en-us/library/ms229042%28v=vs.110%29.aspx).

# Code Style
## Naming Conventions

Choose descriptive names to facilitate self-documenting code.

* Namespaces are PascalCase
* Class and interface names are PascalCase
* Enum names and values are PascalCase
* Private field names are camelCase
* Public field names are PascalCase
* Constant fields are UPPER_CASE
* Property names are PascalCase
* Method names are PascalCase
* Parameters are camelCase
* Acronyms more than two letters are treated as words (i.e. `XmlParser` or `xmlDocument`)
* Abbreviations are avoided (i.e. `xmlDocument` instead of `xmlDoc`)

## Code Format

* Use the Allman indent style, putting the opening `{` brace on a new line.
* There should be two blank lines between blocks of constant declarations, field declarations, property declarations and methods.
* There should be one blank line between method declarations.
* A blank line can be used to separate constant or field declarations into logic blocks.

## Style conventions

* Accessing fields should always be prefixed by `this.`
* Use keywords instead of structures for primitive types.  For example, use `int`, `double`, or `string` instead of `Int32`, `Double`, `String` etc.
* Constants should be declared as `static readonly` with the exception of constants intended to be used in switch statements which need to be declared as `const`.
* Methods in static classes should be explicitly declared as `static`.

## Comments

All committed code is expected to have class, public member, property and method comments.  Generally, if you choose descriptive names, inline comments are only required to explain complex code that may not be immediately understandable.

The URDF/Unity Converter project uses the C# compiler's XML documentation comment style and [recommended tags](https://msdn.microsoft.com/en-us/library/5ast78ax.aspx).  For example:

```csharp
    /// <summary>
    /// Represents a robot model that consists of a set of link and joint elements.
    /// </summary>
    /// <seealso cref="http://wiki.ros.org/urdf/XML/model"/>
    public class Robot
    {
        /// <summary>
        /// The name of the robot model.
        /// </summary>
        /// <value>Required.</value>
        public string Name { get; }


        /// <summary>
        /// Creates a new instance of Robot with empty lists of Links and Joints.
        /// </summary>
        /// <param name="name">The name of the robot</param>
        public Robot(string name)
        {
            // If this was a method with a return value, the method comment would also include 
            /// <returns></returns>
        }
    }
```

## Testing

Committed code should be complete with unit tests for all public methods covering both expected and exception cases.  The URDF/Unity Converter solution includes a project for unit tests, duplicating the main project's structure and containing test classes with the same name as the classes they're testing with "Test" appended.

## MSDN Resources

* [Framework Design Guidelines](https://msdn.microsoft.com/en-us/library/ms229042%28v=vs.110%29.aspx)
* [Naming Guidelines](https://msdn.microsoft.com/en-us/library/ms229002%28v=vs.110%29.aspx)
* [Recommended Tags for Documentation Comments](https://msdn.microsoft.com/en-us/library/5ast78ax.aspx)
* [Walkthrough: Creating and Running Unit Tests](https://msdn.microsoft.com/en-us/library/ms182532.aspx)