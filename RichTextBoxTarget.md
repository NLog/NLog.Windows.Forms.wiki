Log text a Rich Text Box control in an existing or new form. 

Supported in .NET
##Configuration Syntax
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
          controlName="String"
          formName="String"
          width="Integer"
          useDefaultRowColoringRules="Boolean">

<!-- repeated word-colorings -->
    <word-coloring backgroundColor="String" 
                   fontColor="String" ignoreCase="Boolean"
                   regex="String" 
                   style="Enum" 
                   text="String"
                   wholeWords="Boolean"/>

<!-- repeated row-colorings-->
    <row-coloring backgroundColor="String" 
                  condition="Condition" 
                 fontColor="String"
                 style="Enum"/>
  </target>
</targets>
```
Read more about using the [Configuration File](https://github.com/NLog/NLog/wiki/Configuration-file).
##Parameters
###General Options
_name_ - Name of the target.
###Layout Options
_layout_ - Layout used to format log messages. Required. Default: `${longdate}|${level:uppercase=true}|${logger}|${message}`
###Form Options
_height_ - Initial height of the form with rich text box.  
_This parameter is ignored when logging to existing form control._ 

_autoScroll_ - Indicates whether scroll bar will be moved automatically to show most recent log entries.  

_maxLines_ - Maximum number of lines the rich text box will store (or 0 to disable this feature).  
After exceeding the maximum number, first line will be deleted.  

_showMinimized_ - Indicates whether the created form will be initially minimized.  
This parameter is ignored when logging to existing form control.  

_toolWindow_ - Indicates whether the created window will be a tool window. Default: `true`  
_This parameter is ignored when logging to existing form control. Tool windows have thin border, and do not show up in the task bar._

_controlName_ - Name of RichTextBox to which Nlog will write.

_formName_ - Name of the Form on which the control is located. If there is no open form of a specified name then NLog will create a new one.

_width_ - Initial width of the form with rich text box.  
_This parameter is ignored when logging to existing form control._

###Highlighting Options
_wordColoringRules_ - The word highlighting rules. Collection  
Each collection item is represented by \<word-coloring /> element with the following attributes:  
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

_text_ - Text to be matched. You must specify either text or regex.

_wholeWords_ - Indicates whether to match whole words only. Boolean Default: False

_useDefaultRowColoringRules_ - Indicates whether to use default coloring rules.Boolean Default: False

_rowColoringRules_ - The row coloring rules. Collection  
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