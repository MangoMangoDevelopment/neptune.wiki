# Logging for Project Neptune

Project Neptune uses the **[NLog](http://nlog-project.org/)** framework for logging.  NLog is available for use under the [BSD license](https://github.com/NLog/NLog/blob/master/LICENSE.txt).

* Version: 4.2.3

# Using NLog

For an overview of how to use NLog, visit the [quick start tutorial on NLog's github](https://github.com/nlog/nlog/wiki/Tutorial).

## Installing NLog for Visual Studio

In Visual Studio (VS), you need to  install NLog and Nlog.Config via the NuGet package manager.

With the solution open, go to:
* Tools > NuGet Package Manager > Package Manager Console
* Use the command, `Install-Package NLog.Config`
* *Installing the NLog.Config package will install also NLog and NLog.Schema packages*

Alternatively, follow [this walkthrough](http://www.codeproject.com/Tips/1052902/How-to-NLog-with-VisualStudio) with handy screenshots to use VS's graphical NuGet interface to install NLog.

After installing, NLog should appear under the project's References in the VS Solution Explorer and in the `packages` directory in the solution's file structure.

## NLog in Unity
Using NLog in Unity requires NLog.dll and NLog.config within the Assets/Plugins folder, and use of the full .NET Framework. Unity's projects are configure to use a subset of the .NET Framework by default. 

To adjust these settings:
* Edit > Project Settings > Player
* In the Inspector tab under Optimization set Api Compatibility level to .NET 2.0

Having this setup you can now use NLog as expected in Unity.

## Configuration

Resources:
* [Configuration](https://github.com/nlog/NLog/wiki/Configuration-file) wiki on NLog GitHub
* [Tutorial#Configuration](https://github.com/nlog/nlog/wiki/Tutorial#Configuration) wiki on NLog GitHub

The NLog.config file in the project's root directory contains all configuration for NLog.

Project Neptune generates two log files for debug and production logs, and is also configured for debug log output to the console.  The naming scheme for log files is `project_longdate_debug.log` and `project_longdate_prod.log`.  The log format used in both files is `MM-DD-YY HH:MM:SS (LEVEL): MESSAGE`.

### NLog.config

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd NLog.xsd"
      autoReload="true"
      throwExceptions="false"
      internalLogLevel="Off" internalLogFile="c:\temp\nlog-internal.log" >

  <variable name="format" value="${longdate} (${uppercase:${level}}): ${message}" />
  <variable name="projectName" value="PROJECT_NAME" />
  <variable name="localLogDirectory" value="${basedir}/logs/${shortdate}" />

  <targets>

    <target name="debugFile" xsi:type="File" fileName="${localLogDirectory}/${var:projectName}_${longdate}_debug.log" layout="${format}" />
    <target name="debugConsole" xsi:type="ColoredConsole" layout="${format}" />
    <target name="prodFile" xsi:type="File" fileName="${localLogDirectory}/${var:projectName}_${longdate}_prod.log" layout="${format}" />
    <!-- TODO: Use Network target for prod -->

  </targets>

  <rules>

    <logger name="*" minlevel="Debug" writeTo="debugFile" />
    <logger name="*" minlevel="Debug" writeTo="debugConsole" />
    <logger name="*" minlevel="Info" writeTo="prodFile" />

  </rules>
</nlog>
```

## Logging

Import the NLog library:

```csharp
using NLog;
```

Get a Logger object for your class:

```csharp
private static readonly Logger LOGGER = LogManager.GetCurrentClassLogger();

// Or, alternatively:
Logger logger = LogManager.GetLogger("MyClassName");
```

Log something:

```csharp
LOGGER.Trace("Sample trace message");
LOGGER.Debug("Sample debug message");
LOGGER.Info("Sample informational message");
LOGGER.Warn("Sample warning message");
LOGGER.Error("Sample error message");
LOGGER.Fatal("Sample fatal error message");

// Alternatively,  you can call the Log() method 
// and pass log level as the parameter.
LOGGER.Log(LogLevel.Info, "Sample informational message");
```

Format your log message using the usual C# string formatting:

```csharp
public void Foo(String firstName, String lastName)
{
    LOGGER.Debug("The name's {0}, {1} {0}.", lastName, firstName);
}
```

# Best Practices for Logging

* Declare the logger once as a static variable on your class, since NLog is thread-safe.
* Name the logger `LOGGER`.
* Use `LogManager.GetCurrentClassLogger();` to get the logger to protect against changes to the class name.
* Use appropriate log levels!

## Log levels

* Debug: Information useful to the developer while debugging, but not logged in production
* Info: Information useful to understand the program state in production
* Warn: Warnings about exception cases that are non-critical and/or recoverable
* Error: Error messages about program or functionality breaking exception cases
* Fatal: Error messages program-breaking exception cases that are most severe and should never be expected

# See Also

* [NLog](http://nlog-project.org/) project home
* NLog on [GitHub](https://github.com/NLog/NLog)
* A good [Stack Overflow discussion](http://stackoverflow.com/questions/710863/log4net-vs-nlog) that summarizes our research leading to choosing the NLog framework.

