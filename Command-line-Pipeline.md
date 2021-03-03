You can use the converterservices as pipeline command line tool by calling the PipeExec class with a process description file in `xml` format as parameter. Example for a `bat` file:

> SET CP="converterservices-all-xxx.jar"  
> java -cp %CP% de.axxepta.converterservices.proc.PipeExec %1

Example for an XML description file:

<pre><code>&lt;pipeline  
    workPath="/workpath"  
    inputPath="/inputPath"  
    outputPath="/outputpath"  
    useExceptionHandler="true"  
    verbose="true"  
    cleanup="false"&gt;  
    &lt;step type="UNZIP"&gt;  
        &lt;input&gt;folder.zip&lt;/input&gt;  
    &lt;/step&gt;  
    &lt;step type="FILTER"&gt;   
        &lt;param&gt;EXT=JPG&lt;/param&gt;  
    &lt;/step&gt;  
    &lt;step type="MD5_FILTER"/&gt;  
    &lt;step type="LIST"&gt;  
        &lt;param&gt;xml=true&lt;/param&gt;  
    &lt;/step&gt;  
    &lt;step type="COMBINE"&gt;  
        &lt;input type="int"&gt;2&lt;/input&gt; &lt;!-- references output of step 3--&gt;  
        &lt;add&gt;otherFiles&lt;/add&gt;  
    &lt;/step&gt;  
    &lt;step type="ZIP"&gt;  
        &lt;output&gt;newfolder.zip&lt;/output&gt;  
    &lt;/step&gt;  
    &lt;step type="FTP_UP"&gt;  
           &lt;param&gt;HOST=uploadhost.de&lt;/param&gt;  
           &lt;param&gt;SECURE=TRUE&lt;/param&gt;  
           &lt;param&gt;USER=user&lt;/param&gt;  
           &lt;param&gt;PWD=thebfpwd&lt;/param&gt;  
           &lt;param&gt;PATH=pathOnServer&lt;/param&gt;  
    &lt;/step&gt;  
    &lt;error type="MAIL"&gt;  
           &lt;input&gt;standarderrormail.html&lt;/input&gt;  
           &lt;param&gt;HOST=mailhost.de&lt;/param&gt;  
           &lt;param&gt;SECURE=TRUE&lt;/param&gt;  
           &lt;param&gt;USER=user&lt;/param&gt;  
           &lt;param&gt;PWD=thebfpwd&lt;/param&gt;  
           &lt;param&gt;FROM=me@gmx.de&lt;/param&gt;  
           &lt;param&gt;TO=you@gmx.de&lt;/param&gt;  
           &lt;param&gt;HTML=TRUE&lt;/param&gt;  
    &lt;/error&gt;  
&lt;/pipeline&gt;
</code></pre>

For the definition of steps see [Use of Pipeline class in Java](https://github.com/MarkusWb/converterservices/wiki/Use-of-Pipeline-class-in-Java).

Besides the attribute pipeline settings in the example the access parameters can be set as attributes (**{ftp|http|mail}Host**, **{ftp|http|mail}User**, **{ftp|http|mail}Pwd**, **{ftp|http|mail}Port**, **{ftp|http|mail}Secure**, **mailSender**) at the pipeline element.

You can also instantiate a pre-defined pipeline with a `class=classname` attribute where the provided class is in the classpath and implements **IPipelineBuilderProvider**. You have to define and return the pipeline in the `builder()` method as described by [Use of Pipeline class in Java](https://github.com/MarkusWb/converterservices/wiki/Use-of-Pipeline-class-in-Java). You can preset the settings and processing steps, but settings are changable by the XML pipeline definition and more steps can be added dynamically.

If a pipeline is sent to a [webservice](https://github.com/MarkusWb/converterservices/wiki/Web-service#pipeline-execution) instance of _converterservices_ the pipeline can be configured (attribute `useExecptionHandler="true"`) to use the [`ExceptionHandler`](https://github.com/MarkusWb/converterservices/wiki#error-handling) class for reporting if the execution of the pipeline fails. 