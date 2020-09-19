
# OutOfDate
Task definition for the `outofdate` task. This is an
extension of uptodate which allows multible targets and contains an
embedded &lt;parallel&gt; or &lt;sequential&gt; element. If any of
the target file's dates are earlier than any of the source file's
dates, then the specified &lt;parallel&gt; or &lt;sequential&gt;
block is executed. The task may also contain mappers to map source
files to corresponding target files. 

## Parameters
<table cellspacing="0" cellpadding="2" border="1">
	<tbody><tr>
		<th>
			Attribute
		</th>
		<th>
			Description
		</th>
		<th>
			Required
		</th>
	</tr>
	<tr valign="TOP">
		<td>
			property
		</td>
		<td>
			The name of the property to set to the contents of the `value`
			parameter if any of the target files are out of date
		</td>
		<td>
			No
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			value
		</td>
		<td>
			The value to set the property specified by the parameter
			`property` to, if any of the target files are out of
			date
		</td>
		<td>
			No, defaults to "true"
		</td>
	</tr>
      <tr>
        <td valign="top">force</td>
        <td valign="top">
          Force outofdate ("true"/"false"). Default is "false".
        </td>
        <td valign="top">No</td>
      </tr>
      <tr>
        <td valign="top">verbose</td>
        <td valign="top">
          Set vebose logging level for this task ("true"/"false").
          Default is "false".
        </td>
        <td valign="top">No</td>
      </tr>
	<tr valign="TOP">
		<td>
			outputsources
		</td>
		<td>
			The name of a property to set containing the sources that are
			newer that their corresponding targets.
		</td>
		<td>
			No
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			outputtargets
		</td>
		<td>
			The name of a property to set containing the targets that are
			outofDate with respect to their corresponding sources.
		</td>
		<td>
			No
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			alltargets
		</td>
		<td>
			The name of a property to set containing all the targets. This
			is usefull for debugging mapper nested elements.
		</td>
		<td>
			No
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			separator
		</td>
		<td>
			The separator used to separate the files in the properties
			above. If a filename contains the separator, double quotes will be
			placed aroudnd the filename.
		</td>
		<td>
			No, defaults to “ “
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			outputsourcespath
		</td>
		<td>
			The id of a path to create containing the source files that are
			outofdate.
		</td>
		<td>
			No
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			outputtargetspath
		</td>
		<td>
			The id of a path to create containing the target files that
			need to be updated.
		</td>
		<td>
			No
		</td>
	</tr>
	<tr valign="TOP">
		<td>
			alltargetspath
		</td>
		<td>
			The id of a path to create containing all the target files.
            
		</td>
		<td>
			No
		</td>
	</tr>
<tbody>
</table>
## Attributes specified as nested elements

<b>sourcefiles</b> - The list of files which are source files.
This element is required.
  &#13;&#10;  
<b>targetfiles</b> - The list of
files which are target files. 


Both of these nested elements are [Path](http://ant.apache.org/manual/using.html#path)
elements which are are used to select sets or lists of files or
directories
  
The <i>sourcefiles</i> may contain no files. In this case, outofdate will
    check the existance of the <i>targetfiles</i>.

<b>mapper –</b> This is used to map source files to target
files.

As well as the regular attributes for mapper, there is a extra attribute to specify
  the relative directory of the sources.

&#10;  <table cellspacing="0" cellpadding="2" border="1">
    <tbody><tr>
      <td valign="top"><b>Attribute</b></td>
      <td valign="top"><b>Description</b></td>
      <td valign="top"><b>Required</b></td>
    </tr>
    <tr>
      <td valign="top">dir</td>
      <td valign="top">
        The directory to the sources are relative to for the mapper.
        Default is ${base.dir}.
      </td>
      <td valign="top">No</td>
    </tr>
  </tbody></table>
 &#10;

There may be a number of mapper nested elements. 

<b>deletetargets –</b> This is used to delete targets if the
corresponding sources are outofdate.

  
<table cellspacing="0" cellpadding="2" border="1">
    <tbody><tr>
      <td valign="top"><b>Attribute</b></td>
      <td valign="top"><b>Description</b></td>
      <td valign="top"><b>Required</b></td>
    </tr>
    <tr>
      <td valign="top">all</td>
      <td valign="top">
        Whether to delete all the targets ("true"/"false"). Defaults to
        "false".
      </td>
      <td valign="top">No</td>
    </tr>
    <tr>
      <td valign="top">quiet</td>
      <td valign="top">
        Do not display diagnostic messages when deleting targets
        ("true"/ "false"). Defaults to false.
        When set to "true", if a file or directory cannot be deleted,
        no error is reported. This setting emulates the -f option to
        the Unix rm command. Default is "false".
        Setting this to "true" implies setting failonerror to "false"
      </td>
      <td valign="top">No</td>
    </tr>
    <tr>
      <td valign="top">failonerror</td>
      <td valign="top">
        Controls whether an error (such as a failure to delete a file)
        stops the build or is merely reported to the screen.
        Only relevant if quiet is "false".
        Default is "true".
        Controls whether a failure to delete a target stops
        the build or is merely reported to the screen.
      </td>
      <td valign="top">No</td>
    </tr>
  </tbody></table>


## Examples
The following example creates the file ${jrun.file} if is older
that build.xml, or any file in ${lib.dir}.
<pre>        &lt;outofdate&gt;
          &lt;sourcefiles&gt;
            &lt;pathelement path="build.xml"/&gt;
            &lt;fileset dir="${lib.dir}"/&gt;
          &lt;/sourcefiles&gt;
          &lt;targetfiles path="${jrun.file}"/&gt;
          &lt;sequential&gt;
            &lt;mkdir dir="${build.bin.dir}"/&gt;
            &lt;echo file="${jrun.file}" message="java -cp ${jrun.path} $*"/&gt;
            &lt;chmod file="${jrun.file}" perm="ugo+rx"/&gt;
          &lt;/sequential&gt;
        &lt;/outofdate&gt; </pre>
&#10;The following example check the generated files, MODULE.IDS,
acme_agent_mib.h, acme_agent_mib.cpp are older that miblist.txt, or
any file in ${mib.src}, and if so an embedded shellScript is invoked
to update the files.
<pre>        &lt;outofdate&gt;
          &lt;sourcefiles&gt;
            &lt;pathelement path="${agent.src}/miblist.txt"/&gt;
            &lt;fileset dir="${mib.src}"/&gt;
          &lt;/sourcefiles&gt;
          &lt;targetfiles&gt;
            &lt;pathelement path="${rep}/MODULE.IDS"/&gt;
            &lt;pathelement path="${gen-agent}/acme_agent_mib.h"/&gt;
            &lt;pathelement path="${gen-agent}/acme_agent_mib.cpp"/&gt;
          &lt;/targetfiles&gt;
          &lt;sequential&gt;
            &lt;shellscript shell="bash" dir="${agent.src}"&gt;
                    classname=com.agentpp.agentgen.AgentGenConsole
                    h1=${gen-agent}/acme_agent_mib.x
                    ag() {
                        java -cp ${lib.dir}/agentgen.jar $classname ${rep} $@
                    }
                    ag initialize
                    ag load miblist.txt
                    ag generate ACME-AGENT-MIB h &gt; $h1
                    (head -16 $h1; echo "using namespace Agentpp;";
                    tail +16 $h1) &gt; ${gen-agent}/acme_agent_mib.h
                    ag generate ACME-AGENT-MIB c &gt;\
                        ${gen-agent}/acme_agent_mib.cpp
            &lt;/shellscript&gt;
          &lt;/sequential&gt;
        &lt;/outofdate&gt;</pre>
&#10;The following example sets the project <i>manual.outofdate</i> if any
of the xml files are newer than index.html, or if any of the xml
files are newer than their corresponding .html file. A path
identified by <i>sources.path</i>, is created which contains the
sources that fullfilled these conditions.
<pre>    &lt;outofdate property="manual.outofdate" outputsourcespath="sources.path"&gt;
      &lt;sourcefiles&gt;
        &lt;fileset dir="${src.manual}" includes="**/*.xml"/&gt;
      &lt;/sourcefiles&gt;
      &lt;targetfiles path="${doc.manual}/index.html"/&gt;
      &lt;mapper type="glob" dir="${src.manual}" from="*.xml" to="${doc.manual}/*.html"/&gt;
    &lt;/outofdate&gt;
</pre>
&#10;The following assumes that there is a program called <i>gengrammer</i>
that takes a grammer file as an input and generates a .h and a .c
file in the current directory.
<pre>  &lt;outofdate property="manual.outofdate"
             outputsources="grammer.sources"&gt;
    &lt;sourcefiles&gt;
      &lt;fileset dir="${src.grammer}" includes="**/*.y"/&gt;
    &lt;/sourcefiles&gt;
    &lt;mapper type="glob" dir="${src.grammer}" from="*.y" to="${gen.grammer}/*.c"/&gt;
    &lt;mapper type="glob" dir="${src.grammer}" from="*.y" to="${gen.grammer}/*.h"/&gt;
    &lt;sequential&gt;
      &lt;shellscript shell="bash"&gt;
        cd ${gen.grammer}
        for g in ${grammer.sources}
        do
            gengrammer $g
        done
      &lt;/shellscript&gt;
    &lt;/sequential&gt;
  &lt;/outofdate&gt;
</pre>
- - -
Copyright © 2003 Ant-Contrib Project. All rights
Reserved.

