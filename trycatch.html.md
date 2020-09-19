
    
# Trycatch

    
A wrapper that lets you run a set of tasks and optionally run a
    different set of tasks if the first set fails and yet another set
    after the first one has finished.

    
This mirrors Java's try/catch/finally.

    
The tasks inside of the required `<try>`
    element will be run.  If one of them should throw a BuildException
    several things can happen:

    
      
- If there is no `<catch>` block, the
          exception will be passed through to Ant.

      
- If the property attribute has been set, a property of the
          given name will be set to the message of the exception.

      
- If the reference attribute has been set, a reference of the
          given id will be created and point to the exception object.

      
- If there is a `<catch>` block, the tasks
          nested into it will be run.
    

    
If a `<finally>` block is present, the task
    nested into it will be run, no matter whether the first tasks have
    thrown an exception or not.

    
## Parameters
    
<table border="1" cellpadding="2" cellspacing="0">
      <tbody><tr>
        <th>Attribute</th>
        <th>Description</th>
        <th>Required</th>
      </tr>
      <tr>
        <td valign="top">property</td>
        <td valign="top">Name of a property that will receive the
        message of the exception that has been caught (if any)</td>
        <td align="center" valign="top">No.</td>
      </tr>
      <tr>
        <td valign="top">reference</td>
        <td valign="top">Id of a reference that will point to the
        exception object that has been caught (if any)</td>
        <td align="center" valign="top">No</td>
      </tr>
    </tbody></table>

    
## Example

<pre>&lt;trycatch property="foo" reference="bar"&gt;
  &lt;try&gt;
    &lt;fail&gt;Tada!&lt;/fail&gt;
  &lt;/try&gt;

  &lt;catch&gt;
    &lt;echo&gt;In &amp;lt;catch&amp;gt;.&lt;/echo&gt;
  &lt;/catch&gt;

  &lt;finally&gt;
    &lt;echo&gt;In &amp;lt;finally&amp;gt;.&lt;/echo&gt;
  &lt;/finally&gt;
&lt;/trycatch&gt;

&lt;echo&gt;As property: ${foo}&lt;/echo&gt;
&lt;property name="baz" refid="bar" /&gt;
&lt;echo&gt;From reference: ${baz}&lt;/echo&gt;
</pre>

    
results in

<pre>  [trycatch] Caught exception: Tada!
      [echo] In &lt;catch&gt;.
      [echo] In &lt;finally&gt;.
      [echo] As property: Tada!
      [echo] From reference: Tada!
</pre>

    
- - -
    
Copyright © 2002-2003 Ant-Contrib Project. All
    rights Reserved.

  

