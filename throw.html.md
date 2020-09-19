# Throw

Extension of Ant's built-in `<fail>` task that can throw an exception that is given by a reference. This may be useful if you want to rethrow the exception that has been caught by a `<trycatch>` task in the `<catch>` block.

## Parameters

<table cellspacing="0" cellpadding="2" border="1">

<tbody>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Required</th>

</tr>

<tr>

<td valign="top">refid</td>

<td valign="top">Id of the referenced exception.</td>

<td valign="top" align="center">No.</td>

</tr>

</tbody>

</table>

In addition, all attributes of the [`<fail>` task](http://jakarta.apache.org/ant/manual/CoreTasks/fail.html) are supported.

* * *

Copyright © 2002 Ant-Contrib Project. All rights Reserved.