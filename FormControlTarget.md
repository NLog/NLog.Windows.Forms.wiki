Logs text to Windows.Forms.Control.Text property control of specified Name. 

> Platforms Supported: **All** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

## Configuration Syntax
```xml
<targets>
  <target xsi:type="FormControl"
          name="String"
          layout="Layout"
          append="Boolean"
          reverseOrder="Boolean"
          controlName="Layout"
          formName="Layout" />
</targets>
```
Read more about using the [Configuration File](https://github.com/NLog/NLog/wiki/Configuration-file).

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options

* **layout** - Layout used to format log messages. [Layout](Data-types) Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`

### Form Options
* **append** - Indicates whether log text should be appended to the text of the control instead of overwriting it. [Boolean](Data-types) Default: True

* **reverseOrder** - Indicates whether log text should be appended or prepended. [Boolean](Data-types) Default: False

* **controlName** - Name of control to which NLog will log write log text. [Layout](Data-types) Required.

* **formName** - Name of the Form on which the control is located. [Layout](Data-types) Required.