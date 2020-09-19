
# ShellScript
Task definition for the `shellscript` task. This task
allows the user to execute a script against a particular shell
program on a machine. It is an extension of the "exec"
task, and as such, supports the same attributes. One can however use
"shell" instead of "executable". Also the
"command" attribute is not allowed. See the ANT
documentation for a description of the &lt;exec&gt; task parameters.
## Parameters
<table width="854" border="1" cellpadding="2" cellspacing="0">
	<colgroup><col width="84">
	<col width="670">
	<col width="86">
	</colgroup><tbody><tr>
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
			The name of the shell executable which is to be executed. This
			shell must support taking a single parameter whose value is a
			script file which is to be executed.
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
		<td width="86">
&#10;			
		</td>
	</tr>
	<tr valign="TOP">
		<td width="84">
			tmpsuffix
		</td>
		<td width="670">
			The contents of the script are placed in a temporary file. This
			attribute is the extension to use. <b>note: </b>The value must
			contain any dots required. This attribute is usefull for using
			script files with windows 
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
</tbody></table>

## Nested Text

Any nested text is treated as the contents of the script that is
to be executed within the shell. Embedded ant properties will be
converted.

## Examples

<pre>        &lt;shellscript shell="bash" dir="${src.mib.dir}"&gt;
           mibgen -i ../include mib.mib -c ${build.gen.dir}/generated.cpp
           mibgen -i ../include mib.mib -h ${build.gen.dir}/generated.h
        &lt;/shellscript&gt;

        &lt;shellscript shell="sed" outputproperty="sed.output"&gt;
          &lt;arg value="-e"/&gt;
          &lt;arg value="s/FOO/BAR/g"/&gt;
          FOO bar bar bar FOO bar bar
        &lt;/shellscript&gt;

        &lt;shellscript shell="cmd.exe" tmpsuffix=".bat"&gt;
          &lt;arg value="/c"/&gt;
          &lt;arg value="call"/&gt;
          echo hello world
        &lt;/shellscript&gt;

        &lt;shellscript shell="bash"
          dir="${build.bin.dir}"
          inputstring="ls -rt | tail -n 1"
          outputproperty="last.bin.file"/&gt;

        &lt;shellscript executable="perl"&gt;
          print STDOUT "Hello World!\n";
        &lt;/shellscript&gt;

        &lt;shellscript shell="sh" dir="${thirdparty.dist.dir}/lib"&gt;
          rm *.so
          for file in *.0
          do
            x=`echo $file | sed -e's/.0.1.0//'`
            ln -s $file $x
          done
        &lt;/shellscript&gt;</pre>
&#10;  
<br>


<b>Warning:</b>
<pre style="margin-bottom: 0.2in;">
One should be carefull in using
<i>shellscript</i>, as overuse will make your build files difficult
to understand, to maintain and to support multiplatform builds. Use
of <i>cygwin</i> in a windows environment will help. However one
should strive to use the java tasks whereever possible.
</pre>

- - -
Copyright © 2003 Ant-Contrib Project. All rights
Reserved.

