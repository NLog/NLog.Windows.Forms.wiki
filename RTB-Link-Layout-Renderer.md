Converts the result of another layout output into a clickable link in the [RichTextBoxTarget](https://github.com/NLog/NLog.Windows.Forms/wiki/RichTextBoxTarget).  

Requires setting `supportLink` parameter of the target to `true`. Available since NLog.Windows.Forms 4.2.

Supported in .NET Framework and .NET 5 - Windows only. Not supported in .NET Core 

##Configuration Syntax
```
${rtb-link:inner=Layout}
```

##Parameters
###Transformation Options
* _inner_ - Wrapped layout. Layout
