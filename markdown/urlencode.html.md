
    
# Foreach

    
The URLEncode task will encode a given property for use within a
    a URL string.   This value which is actually set will be encoded
    via the `java.net.URLEncoder.encode()` method.
    Typically, you must do this for all parameter values within a URL.

    
## Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">property</td>
        <td valign="top">The name of the property to set.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
      <tr>
        <td valign="top">override</td>
        <td valign="top">If the property is already set, should we change it's value.
            Can be `true` or `false`</td>
        <td align="center" valign="top">No. Defaults to `false`</td>
      </tr>
      <tr>
        <td valign="top">name <i>Deprecated</i></td>
        <td valign="top">The name of the property to set.</td>
        <td align="center" valign="top">No.  Use the `property` attribute
            instead</td>
      </tr>
      <tr>
        <td valign="top">value</td>
        <td valign="top">The value of the property.</td>
        <td align="center" valign="top">No, if refid or location is specified</td>
      </tr>
      <tr>
        <td valign="top">location</td>
        <td valign="top">The location of a file whose absolute path will be the value
        of the property.</td>
        <td align="center" valign="top">No, if value or refid is specified.</td>
      </tr>
      <tr>
        <td valign="top">refid</td>
        <td valign="top">The id of a saved reference whose value will be the value
        of the property.</td>
        <td align="center" valign="top">No, defaults to ",".</td>
      </tr>
    </tbody></table>


    
## Example


The following code

<pre>    `
&lt;urlencode name="file.location" location="C:\\wwwhome\\my reports\\report.xml" /&gt;
`
</pre>

would set the "file.location" property to the value: ` C%3A%5Cwwwhome%5Cmy+reports%5Creport.xml`
which could then be used in a URL.

    
- - -
    
Copyright © 2002-2003 Ant-Contrib Project. All
    rights Reserved.

  

