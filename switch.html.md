# Switch

Task definition for the ANT task to switch on a particular value.

## Parameters

<table cellspacing="0" cellpadding="2" border="1">

<tbody>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Required</th>

</tr>

<tr>

<td valign="top">value</td>

<td valign="top">The value to switch on.</td>

<td valign="top" align="center">Yes.</td>

</tr>

<tr>

<td valign="top">caseinsensitive</td>

<td valign="top">Should we do case insensitive comparisons?</td>

<td valign="top" align="center">No, default is "false"</td>

</tr>

</tbody>

</table>

## Parameters specified as nested elements

At least one `<case>` or `<default>` is required.

### case

An individual case to consider, if the value that is being switched on matches to value attribute of the case, then the nested tasks will be executed.

#### Parameters

<table cellspacing="0" cellpadding="2" border="1">

<tbody>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Required</th>

</tr>

<tr>

<td valign="top">value</td>

<td valign="top">The value to match against the tasks value attribute.</td>

<td valign="top" align="center">Yes.</td>

</tr>

</tbody>

</table>

### default

The default case for when no match is found. Must not appear more than once per task.

## Example

<pre><switch value="${foo}">
  <case value="bar">
    <echo message="The value of property foo is bar" />
  </case>
  <case value="baz">
    <echo message="The value of property foo is baz" />
  </case>
  <default>
    <echo message="The value of property foo is not sensible" />
  </default>
</switch>
</pre>

* * *

Copyright © 2002 Ant-Contrib Project. All rights Reserved.