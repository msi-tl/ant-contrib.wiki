
    
# PropertySelector

    
Selects property names that match a given regular expression and
       returns them in a delimited list

    
## Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">property</td>
        <td valign="top">The name of the property you wish to set.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
      <tr>
        <td valign="top">override</td>
        <td valign="top">If the property is already set, should we change it's value.
            Can be `true` or `false`</td>
        <td align="center" valign="top">No. Defaults to `false`</td>
      </tr>
      <tr>
        <td valign="top">match</td>
        <td valign="top">The regular expression which is used to select
            property names for inclusion in the list.  This follows
            the standard regular expression syntax accepted by ant's
            regular expression tasks.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
      <tr>
        <td valign="top">select</td>
        <td valign="top">A pattern which indicates what selection pattern you want
            in the returned list.  This used the substitution pattern
            syntax to indicate where to insert groupings created as a result
            of the regular expression match.</td>
        <td align="center" valign="top">No. default is "\0".</td>
      </tr>
      <tr>
        <td valign="top">casesensitive</td>
        <td valign="top">Should the match be case sensitive</td>
        <td align="center" valign="top">No. default is "true".</td>
      </tr>
      <tr>
        <td valign="top">delimiter</td>
        <td valign="top">The delimiter used to seperate entries in the resulting
               property</td>
        <td align="center" valign="top">No. default is ",".</td>
      </tr>
      <tr>
        <td valign="top">distinct</td>
        <td valign="top">Should the returned entries be a distinct set (no duplicate
               entries)</td>
        <td align="center" valign="top">No. default is "false".</td>
      </tr>
    </tbody></table>

   
## Select expressions

   Expressions are selected in a the same syntax as a regular expression
   substitution pattern.

   
    
- `\0` indicates the entire property name (default).
        
- `\1` indicates the first grouping
        
- `\2` indicates the second grouping
        
- etc...
       

    
## Example

The following code

<pre>    `
&lt;property name="package.ABC.name" value="abc pack name" /&gt;
&lt;property name="package.DEF.name" value="def pack name" /&gt;
&lt;property name="package.GHI.name" value="ghi pack name" /&gt;
&lt;property name="package.JKL.name" value="jkl pack name" /&gt;
 &lt;propertyselector property="pack.list"
					 delimiter=","
					 match="package\.([^\.]*)\.name"
					 select="\1"
					 casesensitive="false" /&gt;
 `
</pre>

would yield the results

<pre>    `
ABC,DEF,GHI,JKL
`
</pre>

You could then iterate through this list using the [ForEach Task](foreach.html) as follows:

<pre>    `
&lt;foreach list="${pack.list}"
			delimiter=","
			target="print.name"
			param="pack.id" /&gt;
 &lt;target name="print.name" &gt;
  &lt;propertycopy name="pack.name" value="package.${pack.id}.name" /&gt;
  &lt;echo message="${pack.name}" /&gt;
&lt;/target&gt;
`
</pre>

Would print

<pre>    `
  [echo] abc pack name
  [echo] def pack name
  [echo] ghi pack name
  [echo] jkl pack name
`
</pre>


- - -
    
Copyright © 2003 Ant-Contrib Project. All
    rights Reserved.

  

