Converts the result of another layout output into a clickable link in the [RichTextBoxTarget](https://github.com/NLog/NLog.Windows.Forms/wiki/RichTextBoxTarget).  

Requires setting `supportLink` parameter of the target to `true`. Available since NLog.Windows.Forms 4.2.

> Platforms Supported: **All** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

##Configuration Syntax
```
${rtb-link:inner=Layout}
```

##Parameters
###Transformation Options
* _inner_ - Wrapped layout. [Layout](Data-types)
