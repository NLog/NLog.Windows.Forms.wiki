Log text a Rich Text Box control in an existing or new form. 

> Platforms Supported: **All** - Requires nuget-package [NLog.Windows.Forms](https://www.nuget.org/packages/NLog.Windows.Forms/)

## Configuration Syntax

```xml
<targets>
  <target xsi:type="RichTextBox"
          name="String"
          layout="Layout"
          height="Integer"
          autoScroll="Boolean"
          maxLines="Integer"
          showMinimized="Boolean"
          toolWindow="Boolean"
          controlName="Layout"
          formName="Layout"
          width="Integer"
          useDefaultRowColoringRules="Boolean"
          allowAccessoryFormCreation="Boolean"
          messageRetention="Enum"
          supportLinks="Boolean">

    <word-coloring backgroundColor="String" fontColor="String" style="Enum" 
                   text="String" ignoreCase="Boolean" wholeWords="Boolean"
                   regex="String" /> <!-- repeated word-colorings -->

    <row-coloring backgroundColor="String" fontColor="String" style="Enum"
                  condition="Condition" /> <!-- repeated row-colorings-->
  </target>
</targets>
```

Read more about using the [Configuration File](https://github.com/NLog/NLog/wiki/Configuration-file).

## Parameters
### General Options
* **name** - Name of the target.

### Layout Options
* **layout** - Layout used to format log messages. Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message:withexception=true}`

* **supportLinks** - Indicates whether results of [`${rtb-link}`](https://github.com/NLog/NLog.Windows.Forms/wiki/RTB-Link-Layout-Renderer) layout renderer would work as links (introduced in NLog.Windows.Forms 4.2). Default: `false`.  
Set to `true` and use `${rtb-link}` layout renderer to add links to log messages in the attached control. Setup link click handler via `RichTextBoxTarget.LinkClicked` event. Use `RichTextBoxTarget.GetTargetByControl(RichTextBox control)` static method to access a target attached to a specific RichTextBox control.  
_Note that setting_ `supportLinks` _to_ `true` _would set target control's_ [`DetectUrls`](https://msdn.microsoft.com/en-us/library/system.windows.forms.richtextbox.detecturls(v=vs.110).aspx) _property to_ `false`. Not Supported in .NET Core 3.1. Supported in .NET Framework and .NET 5

### Form Options
* **height** - Initial height of the form with rich text box.  
  > _This parameter is ignored when logging to existing form control._ 

* **autoScroll** - Indicates whether scroll bar will be moved automatically to show most recent log entries.  

* **maxLines** - Maximum number of lines the rich text box will store (or 0 to disable this feature).  
  > After exceeding the maximum number, first line will be deleted.  

* **showMinimized** - Indicates whether the created form will be initially minimized.  
  > This parameter is ignored when logging to existing form control.  

* **toolWindow** - Indicates whether the created window will be a tool window. Default: `true`  
  > _This parameter is ignored when logging to existing form control. Tool windows have thin border, and do not show up in the task bar._

* **controlName** - Name of RichTextBox to which Nlog will write.
  > NLog v6 changed type from string to `Layout`

* **formName** - Name of the Form on which the control is located. If there is no open form of a specified name then NLog will create a new one.
  > NLog v6 changed type from string to `Layout`

* **width** - Initial width of the form with rich text box.  
  > _This parameter is ignored when logging to existing form control._

* **allowAccessoryFormCreation** - Indicates whether to create a new window if existing form control is not found (introduced in NLog.Windows.Forms 4.1). Default: `true`  
  * If set to `true` and no control matching specified `formName` and `controlName` combination is found during target initialization then a new window with a RichTextBox is created. Window parameters are governed by `width`, `height`, `toolWindow` and `showMinimized` options. If matching control is found during `RichTextBoxTarget.ReInitializeAllTextboxes(form)` call, created window is destroyed and logging continues into newly found control.  
  * If set to `false` no log messages are shown unless the matching control is found during target initialization or `RichTextBoxTarget.ReInitializeAllTextboxes(form)` call.   

* **messageRetention** - Determines what happens with the log messages that were issued when no target is attached or when switching to another control (introduced in NLog.Windows.Forms 4.1). Default: `None`. Possible values:
  * _None_ - Just skip logging events when no target control attached. Only new messages would be sent to rich text box after attachment. No additional resources are spent on this.
  * _OnlyMissed_ - Store logging events only during periods when no target control attached. Only these messages would be sent to new rich text box after attachment. Messages that were sent to previous textbox are not stored and would not be shown. Number of events stored is limited by `maxLines` option.
  * _All_ - Store all events in an internal queue. After attaching to a new control all the stored messages would be repeated in it, including messages that were sent to previous textbox. Number of events stored is limited by `maxLines` option.   

_Note that all values except_ `None` _require_ `maxLines` _option to be set to a non-zero value._

### Highlighting Options

* **useDefaultRowColoringRules** - Indicates whether to use default coloring rules. Boolean Default: `False`
  > Default Rules: 
  > - Trace: DarkGray & italic text
  > - Debug: Gray text
  > - Info: Black text 
  > - Warn: Orange and underlined text
  > - Error: Red text, bold & italic
  > - Fatal: White & bold text with red background 

* **wordColoringRules** - The word highlighting rules. Collection  
Each collection item is represented by \<word-coloring /> element with the following attributes:  
  * _backgroundColor_ - Background color. Names are identical with KnownColor enum extended with Empty value which means that background color won't be changed. Default: Empty
  * _fontColor_ - Font color. Names are identical with KnownColor enum extended with Empty value which means that font color won't be changed. Default: Empty
  * _text_ - Text to be matched. You must specify either text or regex.
  * _ignoreCase_ - Indicates whether to ignore case when comparing texts. Boolean Default: False
  * _wholeWords_ - Indicates whether to match whole words only. Boolean Default: False
  * _regex_ - Regular expression to be matched. You must specify either text or regex.
  * _style_ - Font style of matched text. Possible values are the same as in FontStyle enum in System.Drawing.
    Possible values:
    * Bold -
    * Italic -
    * Regular -
    * Strikeout -
    * Underline - Possible values are the same as in FontStyle enum in System.Drawing

![image](https://user-images.githubusercontent.com/5808377/103383483-2698f980-4af3-11eb-86d8-0e7ff0ec034e.png)

* **rowColoringRules** - The row coloring rules. Collection  
Each collection item is represented by \<row-coloring /> element with the following attributes:  
  * _backgroundColor_ - Background color. Names are identical with KnownColor enum extended with Empty value which means that background color won't be changed. Default: Empty
  * _fontColor_ - Font color. Names are identical with KnownColor enum extended with Empty value which means that font color won't be changed. Default: Empty
  * _ignoreCase_ - Indicates whether to ignore case when comparing texts. Boolean Default: False
  * _regex_ - Regular expression to be matched. You must specify either text or regex.
  * _style_ - Font style of matched text. Possible values are the same as in FontStyle enum in System.Drawing.  
    Possible values:
    * Bold -
    * Italic -
    * Regular -
    * Strikeout -
    * Underline -
    Possible values are the same as in FontStyle enum in System.Drawing

## Performance and application unresponsive
When an application-thread is logging to the RichTextBox, then it must post a message to the application message-pump, so the GUI-thread can update the RichTextBox. If the application-thread is logging frequently then it will fill up the application message-pump, and the entire application will hang or become unresponsive.

NLog.Windows.Forms ver 6.0.3 adds support for batch-writing, so instead of posting a message to application message-pump for each LogEvent, then it will post a batch of LogEvents. This requires that RichTextBox-Target is wrapped in [AsyncWrapper-Target](https://github.com/nlog/NLog/wiki/AsyncWrapper-target) (Ex. `<targets async="true">`).

If the application-thread is logging so frequently that batch-writing also fails to protect the application message-pump, then one can also use these options to throttle the [AsyncWrapper-Target](https://github.com/nlog/NLog/wiki/AsyncWrapper-target):
- `FullBatchSizeWriteLimit`= 1 (Ensure the background-writer-thread must reschedule before writing next batch)
- `TimeToSleepBetweenBatches` = 50 (How many milliseconds delay before background-writer-thread writes each batch)