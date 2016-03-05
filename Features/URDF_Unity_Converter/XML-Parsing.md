# Parsing XML with .NET
## DOM vs. SAX

*DOM* stores the entire XML document as a tree model in memory.  DOM has the overhead of parsing the entire document into memory before using it, but is generally easier to use via tree traversal.

In C#, XmlDocument and related classes implement the DOM approach XML parsing.

*SAX* is a stream-based processor that triggers events as XML is parsed. SAX only loads the XML currently being parsed into memory, but is generally more difficult to use since you must parse node by node.

In C#, XmlReader and related classes implement the SAX approach to XML parsing.

Learn more at this StackOverflow [thread](http://stackoverflow.com/questions/6828703/what-is-the-difference-between-sax-and-dom).

## URDF/Unity Conversion
The URDF/Unity Convertion project uses C#.NET **XmlDocument** library for ease of usability in the absence of memory constraints.

# XmlDocument
## Helpful resources

* [MSDN Documentation](https://msdn.microsoft.com/en-us/library/system.xml.xmldocument%28v=vs.110%29.aspx)
* Usage examples on StackOverflow: [1](http://stackoverflow.com/a/55840), [2](http://stackoverflow.com/a/642314)

## Example Usage

```csharp
    string xml =
        @"<?xml version='1.0'?>
            <robot name='myfirst' >
              <link name='base_link'>
                <visual>
                  <geometry>
                    <cylinder length='0.6' radius='0.2'/>
                  </geometry>
                </visual>
              </link>
            </robot>";

    XmlDocument xmlDoc = new XmlDocument();
    xmlDoc.Load(XmlReader.Create(new StringReader(xml))); // Or: xmlDoc.Load("fileName.xml");
    XmlNodeList nodeList = xmlDoc.DocumentElement.GetElementsByTagName("link");

    foreach (XmlNode node in nodeList)
    {
        XmlAttributeCollection attributes = node.Attributes;
        XmlAttribute nameNode = (XmlAttribute)attributes.GetNamedItem("name");
        Console.WriteLine("Link name: " + nameNode.Value);

        foreach (XmlNode node in linkNode.ChildNodes)
        {
            if (node.NodeType == XmlNodeType.Element)
            {
                switch (node.Name)
                {
                    case "visual":
                        XmlElement geometryNode = (XmlElement)node.SelectSingleNode("geometry");
                        // ...
                        break;
                }
            }
        }
    }
```

# Code Style Notes

Contributions to the URDF/Unity Conversion project should adhere to the following practices.

* When working with an [XmlNode](https://msdn.microsoft.com/en-us/library/system.xml.xmlnode%28v=vs.110%29.aspx), cast to the subclass for its [node type](https://msdn.microsoft.com/en-us/library/system.xml.xmlnodetype%28v=vs.110%29.aspx) to enhance code readability.  (Also, some property values have different meaning depending on the node type.)  For example:

        public void Parse(XmlNode node)
        {
            XmlAttributeCollection attributes = node.Attributes;
            XmlAttribute nameNode = (XmlAttribute)attributes.GetNamedItem("name");
            // ...
        }


