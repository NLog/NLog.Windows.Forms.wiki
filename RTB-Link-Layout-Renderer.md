Converts the result of another layout output into a clickable link in the [RichTextBoxTarget](https://github.com/NLog/NLog.Windows.Forms/wiki/RichTextBoxTarget).  

Requires setting `supportLink` parameter of the target to `true`. Available since NLog.Windows.Forms 4.2.

> Platforms Supported: **All** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

## Configuration Syntax
```
${rtb-link:inner=Layout}
```

## Parameters

* _inner_ - Wrapped layout. [Layout](Data-types)

## Notes

See also [NLog.Windows.Forms 4.2 - Release Notes](https://nlog-project.org/2015/12/28/nlog-windows-forms-4-2-has-been-released.html)

![alt](https://cloud.githubusercontent.com/assets/2208971/11904732/307d2e78-a5d3-11e5-9943-be6871dd9fac.png)

The current implementation is not optimal, since modifies and stores additional data in the LogEventInfo.Properties dictionary (LogEventInfo should stay immutable), thus causing unexpected side-effects when using structured logging.