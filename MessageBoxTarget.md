Pops up log messages as message boxes. 

Supported in .NET, .NET Core 3.1 and .NET 5 - Windows only

## Configuration Syntax
```xml
<targets>
  <target xsi:type="MessageBox" name="String" layout="Layout" caption="Layout" />
</targets>
```

## Parameters

### General Options
- _name_ - Name of the target.

### Layout Options
- _layout_ - Layout used to format log messages. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`

### UI Options
- _caption_ - Message box title. [Layout](Data-types)