
    
# IniFile

    
Build and Edit Windows .ini files.  Only the simple edits,
       `remove` and `set` are allowed.  Set
       has limited computation capability which is described later.

    
## Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">source</td>
        <td valign="top">The name source .ini file to read in.</td>
        <td align="center" valign="top">No.</td>
      </tr>
      <tr>
        <td valign="top">dest</td>
        <td valign="top">The name destination .ini file to write.</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
    </tbody></table>


    
## Parameters specified as nested elements

    
`remove`
    <table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">section</td>
        <td valign="top">The name of the section</td>
        <td align="center" valign="top">Yes.</td>
      </tr>
      <tr>
        <td valign="top">property</td>
        <td valign="top">The name property.</td>
        <td align="center" valign="top">No. If not supplied, the entire
           section will be removed</td>
      </tr>
    </tbody></table>

`set`
<table border="1" cellpadding="2" cellspacing="0">
  <tbody><tr>
	<th>Attribute</th>
	<th>Description</th>
	<th>Required</th>
  </tr>
  <tr>
	<td valign="top">section</td>
	<td valign="top">The name of the section</td>
	<td align="center" valign="top">Yes.</td>
  </tr>
  <tr>
	<td valign="top">property</td>
	<td valign="top">The name property.</td>
	<td align="center" valign="top">Yes.</td>
  </tr>
  <tr>
	<td valign="top">value</td>
	<td valign="top">The value to set the property to.</td>
	<td align="center" valign="top">No, if
	   `operation` is specified.</td>
  </tr>
  <tr>
	<td valign="top">operation</td>
	<td valign="top">The operation to perform on the existing value.
	   Possible values are "+" and "-", which add and subtract 1,
	   respectively from the existing value.  If the value doesn't
	   already exist, the set is not performed.</td>
	<td align="center" valign="top">No, if `value`
	   is specified.</td>
  </tr>
</tbody></table>

    
## Example

<pre>
&lt;inifile source="myprog.ini" dest="myprog.new.ini"&gt;
   &lt;set section="Section1" property="release-date" value="${todays.date}" /&gt;
   &lt;set section="Section1" property="build-number" operation="+" /&gt;
   &lt;remove section="Section2" property="useless" /&gt;
   &lt;remove section="OutdatedSection" /&gt;
&lt;/inifile&gt;
</pre>


    
- - -
    
Copyright © 2002-2003 Ant-Contrib Project. All
    rights Reserved.

  

