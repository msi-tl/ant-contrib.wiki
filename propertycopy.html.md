
    
# Propertycopy

    
Copies the value of a named property to another property.  This
    is useful when you need to plug in the value of another property
    in order to get a property name and then want to get the value of
    that property name.

    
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
        <td valign="top">from</td>
        <td valign="top">The name of the property you wish to copy the
        value from.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
      <tr>
        <td valign="top">silent</td>
        <td valign="top">Do you want to suppress the error if the
        "from" property does not exist, and just not set the
        property "name".</td>
        <td align="center" valign="top">No, default is "false".</td>
      </tr>
    </tbody></table>

    
## Example
<pre>&lt;property name="org" value="MyOrg" /&gt;
&lt;property name="org.MyOrg.DisplayName" value="My Organiziation" /&gt;
&lt;propertycopy name="displayName" from="org.${org}.DisplayName" /&gt;
</pre>

    
Sets `displayName` to "My
    Organiziation".

    
- - -
    
Copyright © 2002 Ant-Contrib Project. All
    rights Reserved.

  

