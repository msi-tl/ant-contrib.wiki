
    
# TimestampSelector

    
The TimestampSelector task takes either a nested &lt;path&gt; element,
       or a path reference, and sets either a named property, or a `path`
       instance to absolute pathnames of the files with either the N latest or earliest
       modification dates (based on the `age` attribute)

    
## Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">property</td>
        <td valign="top">The property to set with the most recently modified file.  Mutually
            exclusive with the `outputsetid` attribute.</td>
        <td align="center" valign="top">Yes, if `outputsetid` is not specified.</td>
      </tr>
      <tr>
        <td valign="top">outputsetid</td>
        <td valign="top">The id of a `path` instance which will contain the
           resulting list of files.  This id should not already exist.  Mutually exclusive
           with the `property` attribute</td>
        <td align="center" valign="top">Yes, if `property` is note specified.</td>
      </tr>
      <tr>
        <td valign="top">count</td>
        <td valign="top">The number of files to find.  If more than 1, than the
           files in the output appear in the order indicated by the `age`
           attribute.</td>
        <td align="center" valign="top">No.  Defaults to `1<code></code>`</td>
      </tr>
      <tr>
        <td valign="top">age</td>
        <td valign="top">The age of the files to retrieve, either `eldest`
            or `youngest`.  Defaults to `youngest`.</td>
        <td align="center" valign="top">No.  Defaults to `1<code></code>`</td>
      </tr>
      <tr>
        <td valign="top">pathSep</td>
        <td valign="top">The path separator to separate paths with when using the
            `property` attribute in conjunction with the `count`
            attribute</td>
        <td align="center" valign="top">No.  Defaults to `,<code></code>`</td>
      </tr>
      <tr>
        <td valign="top">pathref</td>
        <td valign="top">Id of the path to find the most recently modified file in.</td>
        <td align="center" valign="top">No, if a `path` subelement is
                 specified.</td>
      </tr>
    </tbody></table>

    
## Parameters specified as nested elements

    
[<h3>path</h3>]()

    
[Path](http://ant.apache.org/manual/using.html#path)
    is used to select sets of files or directories in which to find the
    most recently modified file

    
## Example

    
### Using a path reference
    
<pre>    `
     &lt;path id="mypath"&gt;
       &lt;fileset dir="${log.dir}"&gt;
         &lt;include name="update*.log" /&gt;
       &lt;/fileset&gt;
    &lt;path&gt;
    &lt;timestampselector property="most.recent.logs"
                        pathref="mypath" count="3"
                        pathsep=";" /&gt;
     &lt;echo message="${most.recent.logs}" /&gt;
    `
    </pre>

    
### Using a nested `path` element
    
<pre>    `
     &lt;timestampselector property="most.recent.logs"
                        count="3"
                        pathsep=";" &gt;
      &lt;path&gt;
         &lt;fileset dir="${log.dir}"&gt;
           &lt;include name="update*.log" /&gt;
         &lt;/fileset&gt;
      &lt;path&gt;
    &lt;/timestampselector&gt;
     &lt;echo message="${most.recent.logs}" /&gt;
    `
    </pre>

    
### Outputing to a `path` element
    
<pre>    `
     &lt;timestampselector outputsetref="most.recent.logs"
                        pathref="mypath" count="3"&gt;
      &lt;path&gt;
         &lt;fileset dir="${log.dir}"&gt;
           &lt;include name="update*.log" /&gt;
         &lt;/fileset&gt;
      &lt;path&gt;
    &lt;/timestampselector&gt;
     &lt;copy todir="somedir"&gt;
      &lt;path refid="most.recent.logs" /&gt;
    &lt;/copy&gt;
    `
    </pre>

    
- - -
    
Copyright © 2002-2003 Ant-Contrib Project. All
    rights Reserved.

  

