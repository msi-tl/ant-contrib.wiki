# ShellScript

Task definition for the `shellscript` task. This task allows the user to execute a script against a particular shell program on a machine. It is an extension of the "exec" task, and as such, supports the same attributes. One can however use "shell" instead of "executable". Also the "command" attribute is not allowed. See the ANT documentation for a description of the <exec> task parameters.

## Parameters

<table width="854" cellspacing="0" cellpadding="2" border="1"><colgroup><col width="84"> <col width="670"> <col width="86"></colgroup>

<tbody>

<tr>

<th width="84">

Attribute

</th>

<th width="670">

Description

</th>

<th width="86">

Required

</th>

</tr>

<tr>

<td width="84" valign="TOP">

shell

</td>

<td width="670" valign="TOP">

The name of the shell executable which is to be executed. This shell must support taking a single parameter whose value is a script file which is to be executed.

</td>

<td width="86">

Yes

</td>

</tr>

<tr>

<td width="84" valign="TOP">

executable

</td>

<td width="670" valign="TOP">

Same as “shell”

</td>

<td width="86"></td>

</tr>

<tr valign="TOP">

<td width="84">

tmpsuffix

</td>

<td width="670">

The contents of the script are placed in a temporary file. This attribute is the extension to use. **note:** The value must contain any dots required. This attribute is usefull for using script files with windows

</td>

<td width="86">

No

</td>

</tr>

<tr valign="TOP">

<td width="84">

inputstring

</td>

<td width="670">

This is placed in the script file.

</td>

<td width="86">

No

</td>

</tr>

</tbody>

</table>

## Nested Text

Any nested text is treated as the contents of the script that is to be executed within the shell. Embedded ant properties will be converted.

## Examples

<pre>        <shellscript shell="bash" dir="${src.mib.dir}">
           mibgen -i ../include mib.mib -c ${build.gen.dir}/generated.cpp
           mibgen -i ../include mib.mib -h ${build.gen.dir}/generated.h
        </shellscript>

        <shellscript shell="sed" outputproperty="sed.output">
          <arg value="-e"/>
          <arg value="s/FOO/BAR/g"/>
          FOO bar bar bar FOO bar bar
        </shellscript>

        <shellscript shell="cmd.exe" tmpsuffix=".bat">
          <arg value="/c"/>
          <arg value="call"/>
          echo hello world
        </shellscript>

        <shellscript shell="bash"
          dir="${build.bin.dir}"
          inputstring="ls -rt | tail -n 1"
          outputproperty="last.bin.file"/>

        <shellscript executable="perl">
          print STDOUT "Hello World!\n";
        </shellscript>

        <shellscript shell="sh" dir="${thirdparty.dist.dir}/lib">
          rm *.so
          for file in *.0
          do
            x=`echo $file | sed -e's/.0.1.0//'`
            ln -s $file $x
          done
        </shellscript></pre>

**Warning:**

One should be carefull in using _shellscript_, as overuse will make your build files difficult to understand, to maintain and to support multiplatform builds. Use of _cygwin_ in a windows environment will help. However one should strive to use the java tasks whereever possible.

* * *

Copyright © 2003 Ant-Contrib Project. All rights Reserved.