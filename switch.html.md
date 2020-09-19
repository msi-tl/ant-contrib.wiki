
    
# Switch

    
Task definition for the ANT task to switch on a particular value.

    
## Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">value</td>
        <td valign="top">The value to switch on.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
      <tr>
        <td valign="top">caseinsensitive</td>
        <td valign="top">Should we do case insensitive comparisons?</td>
        <td align="center" valign="top">No, default is "false"</td>
      </tr>
    </tbody></table>

    
## Parameters specified as nested elements

    
At least one `&lt;case&gt;` or
    `&lt;default&gt;` is required.

    
### case

    
An individual case to consider, if the value that is being
    switched on matches to value attribute of the case, then the
    nested tasks will be executed.

    
#### Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">value</td>
        <td valign="top">The value to match against the tasks value attribute.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
    </tbody></table>

    
### default

    
The default case for when no match is found.  Must not appear
    more than once per task.

    
## Example

<pre>&lt;switch value="${foo}"&gt;
  &lt;case value="bar"&gt;
    &lt;echo message="The value of property foo is bar" /&gt;
  &lt;/case&gt;
  &lt;case value="baz"&gt;
    &lt;echo message="The value of property foo is baz" /&gt;
  &lt;/case&gt;
  &lt;default&gt;
    &lt;echo message="The value of property foo is not sensible" /&gt;
  &lt;/default&gt;
&lt;/switch&gt;
</pre>

    
- - -
    
Copyright © 2002 Ant-Contrib Project. All
    rights Reserved.

  

