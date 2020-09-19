# TimestampSelector

The TimestampSelector task takes either a nested <path> element, or a path reference, and sets either a named property, or a `path` instance to absolute pathnames of the files with either the N latest or earliest modification dates (based on the `age` attribute)

## Parameters

<table cellspacing="0" cellpadding="2" border="1">

<tbody>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Required</th>

</tr>

<tr>

<td valign="top">property</td>

<td valign="top">The property to set with the most recently modified file. Mutually exclusive with the `outputsetid` attribute.</td>

<td valign="top" align="center">Yes, if `outputsetid` is not specified.</td>

</tr>

<tr>

<td valign="top">outputsetid</td>

<td valign="top">The id of a `path` instance which will contain the resulting list of files. This id should not already exist. Mutually exclusive with the `property` attribute</td>

<td valign="top" align="center">Yes, if `property` is note specified.</td>

</tr>

<tr>

<td valign="top">count</td>

<td valign="top">The number of files to find. If more than 1, than the files in the output appear in the order indicated by the `age` attribute.</td>

<td valign="top" align="center">No. Defaults to `1`</td>

</tr>

<tr>

<td valign="top">age</td>

<td valign="top">The age of the files to retrieve, either `eldest` or `youngest`. Defaults to `youngest`.</td>

<td valign="top" align="center">No. Defaults to `1`</td>

</tr>

<tr>

<td valign="top">pathSep</td>

<td valign="top">The path separator to separate paths with when using the `property` attribute in conjunction with the `count` attribute</td>

<td valign="top" align="center">No. Defaults to `,`</td>

</tr>

<tr>

<td valign="top">pathref</td>

<td valign="top">Id of the path to find the most recently modified file in.</td>

<td valign="top" align="center">No, if a `path` subelement is specified.</td>

</tr>

</tbody>

</table>

## Parameters specified as nested elements

<a name="path">

### path

</a>

[Path](http://ant.apache.org/manual/using.html#path) is used to select sets of files or directories in which to find the most recently modified file

## Example

### Using a path reference

<pre>    `<path id="mypath">
       <fileset dir="${log.dir}">
         <include name="update*.log" />
       </fileset>
    <path>
    <timestampselector property="most.recent.logs"
                        pathref="mypath" count="3"
                        pathsep=";" />

    <echo message="${most.recent.logs}" />` 
    </pre>

### Using a nested `path` element

<pre>    `<timestampselector property="most.recent.logs"
                        count="3"
                        pathsep=";" >
      <path>
         <fileset dir="${log.dir}">
           <include name="update*.log" />
         </fileset>
      <path>
    </timestampselector>

    <echo message="${most.recent.logs}" />` 
    </pre>

### Outputing to a `path` element

<pre>    `<timestampselector outputsetref="most.recent.logs"
                        pathref="mypath" count="3">
      <path>
         <fileset dir="${log.dir}">
           <include name="update*.log" />
         </fileset>
      <path>
    </timestampselector>

    <copy todir="somedir">
      <path refid="most.recent.logs" />
    </copy>` 
    </pre>

* * *

Copyright © 2002-2003 Ant-Contrib Project. All rights Reserved.