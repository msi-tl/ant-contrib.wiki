<div class="chapter" lang="en">

<div class="titlepage">

<div>

<div>

## <a name="antfetch"></a>AntFetch

</div>

</div>

</div>

AntFetch is identical to the standard 'Ant' task, except that it allows properties from the new project to be set in the original project.

Some background may be in order: When the <ant> task is used, in actuality, a new Ant project is created, and depending on the inheritAll property, it is populated with properties from the original project. Then the target in this new project is executed. Any properties set in the new project remain with that project, they do not get "passed back" to the original project. So, for example, if the target in the new project sets a property named "image.directory", there is no reference to that property in the original. Here's an example of what I mean:

Suppose that the "fillImageDirectory" target sets a property named "image.directory" and I call the following:

<table border="0" bgcolor="#E0E0E0">

<tbody>

<tr>

<td>

<pre class="programlisting">

    <ant dir="${image.project} target="fillImageDirectory"/>
    <echo>${image.directory}</echo>

</pre>

</td>

</tr>

</tbody>

</table>

The output of the echo task will be ${image.directory}, not whatever was set in the "fillImageDirectory" target.

The AntFetch task allows that image.directory property to be set in the original project. The attributes for AntFetch are identical to the 'Ant' task, with one additional, optional attibute. This attribute is named "return" and can be either a single property name or a comma separated list of property names.

Assuming that "fillImageDirectory" actually sets a property named "image.directory", the following example will print out the directory name:

<table border="0" bgcolor="#E0E0E0">

<tbody>

<tr>

<td>

<pre class="programlisting">

    <antfetch dir="${image.project} target="fillImageDirectory" return="image.directory"/>
    <echo>${image.directory}</echo>

</pre>

</td>

</tr>

</tbody>

</table>

And this one will also print out the thumbnail directory:

<table border="0" bgcolor="#E0E0E0">

<tbody>

<tr>

<td>

<pre class="programlisting">

    <antfetch dir="${image.project} target="fillImageDirectory" return="image.directory, thumbnail.directory"/>
    <echo>${image.directory}</echo>
    <echo>${thumbnail.directory}</echo>

</pre>

</td>

</tr>

</tbody>

</table>

The attributes for AntFetch are identical to the 'ant' task, with one additional, optional attibute. This attribute is named "return" and can be either a single property name or a comma separated list of property names.

<div class="table"><a name="N10B35"></a>

**Table 14.1. AntFetch Attributes**

<table summary="AntFetch Attributes" border="1"><colgroup><col> <col> <col> <col></colgroup> 

<thead>

<tr>

<th>Attribute</th>

<th>Description</th>

<th>Default</th>

<th>Required</th>

</tr>

</thead>

<tbody>

<tr>

<td>return</td>

<td>A comma separated list of property names. Whitespace is allowed, so either "a,b" or "a, b" are acceptable.</td>

<td>None</td>

<td>No</td>

</tr>

</tbody>

</table>

</div>

For other attribute and nested element information and more examples, see the documentation for the "ant" task in the Ant documentation.

</div>

* * *

Copyright © 2003 Ant-Contrib Project. All rights Reserved.