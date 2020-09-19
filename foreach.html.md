# Foreach

The foreach task iterates over a list, a list of paths, or both. If both, list and paths, are specified, the list will be evaluated first. Nested paths are evaluated in the order they appear in the task.

## Parameters

<table cellspacing="0" cellpadding="2" border="1">

<tbody>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Required</th>

</tr>

<tr>

<td valign="top">list</td>

<td valign="top">The list of values to process, with the delimiter character, indicated by the "delimiter" attribute, separating each value.</td>

<td valign="top" align="center">Yes, unless a nested Fileset has been specified.</td>

</tr>

<tr>

<td valign="top">target</td>

<td valign="top">Name of the target to call for each token or matched file.</td>

<td valign="top" align="center">Yes</td>

</tr>

<tr>

<td valign="top">param</td>

<td valign="top">Name of the parameter to pass the tokens or files in as to the target.</td>

<td valign="top" align="center">Yes</td>

</tr>

<tr>

<td valign="top">delimiter</td>

<td valign="top">The delimiter characters that separates the values in the "list" attribute. Each character in the supplied string can act as a delimiter. This follows the semantics of the StringTokenizer class.</td>

<td valign="top" align="center">No, defaults to ",".</td>

</tr>

<tr>

<td valign="top">inheritall</td>

<td valign="top">If `true`, pass all properties to the called target. Defaults to `false`.</td>

<td valign="top" align="center">No</td>

</tr>

<tr>

<td valign="top">inheritrefs</td>

<td valign="top">If `true`, pass all references to the the called target. Defaults to `false`.</td>

<td valign="top" align="center">No</td>

</tr>

<tr>

<td valign="top">parallel</td>

<td valign="top">If `true`, all instances of the called target will execute in parallel. Defaults to `false`, which forces sequential execution of the targets. It is up to the caller to ensure that parallel execution is safe. This is accomplished through the means of the "parallel" task contained in the ANT core.</td>

<td valign="top" align="center">No</td>

</tr>

<tr>

<td valign="top">maxThreads</td>

<td valign="top">The maximum number of allowable threads when executing in parallel.</td>

<td valign="top" align="center">No. Defaults to 5.</td>

</tr>

<tr>

<td valign="top">trim</td>

<td valign="top">If `true`, any leading or trailing whitespace will be removed from the list item before it is passed to the requested target</td>

<td valign="top" align="center">No. Defaults to false.</td>

</tr>

</tbody>

</table>

## Parameters specified as nested elements

<a name="path">

### path

</a>

[Path](http://ant.apache.org/manual/using.html#path)s are used to select sets of files or directories to iterate over.

Using a path allows you to determine the order by which files are considered by using [filelist](http://ant.apache.org/manual/CoreTypes/filelist.html)s or explicit `pathelements`. You also can specify whether you want to iterate over files or directories by chosing either filesets or [dirset](http://ant.apache.org/manual/CoreTypes/dirset.html)s.

<a name="fileset">

### fileset

</a>

[FileSet](http://ant.apache.org/manual/CoreTypes/fileset.html)s are used to select sets of files to iterate over. **This element is deprecated, use [nested path elements](#path) instead.**

### param

Specifies the properties to set before running the specified target. See [property](http://ant.apache.org/manual/CoreTasks/property.html) for usage guidelines.

### <a name="reference">reference</a>

Used to chose references that shall be copied into the new project, optionally changing their id.

<table cellspacing="0" cellpadding="2" border="1">

<tbody>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Required</th>

</tr>

<tr>

<td valign="top">refid</td>

<td valign="top">The id of the reference in the calling project.</td>

<td valign="top" align="center">Yes</td>

</tr>

<tr>

<td valign="top">torefid</td>

<td valign="top">The id of the reference in the called project.</td>

<td valign="top" align="center">No, defaults to the value of refid.</td>

</tr>

</tbody>

</table>

* * *

Copyright © 2002-2004 Ant-Contrib Project. All rights Reserved.