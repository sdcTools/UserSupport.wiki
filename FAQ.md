## Supported OSs?
  - Build versions are ...

## How can I call tauArgus from SAS?

If you use version `4.1.0` (or higher) of **tauArgus** you can call **tauArgus** with the help of a batch file as follows:  

<pre><code>%macro call_tauargus(path_tau_exe, path_java_exe, path_arb, path_tauargus_log);  
    data _NULL_;  
        path = "cd &path_tau_exe.";  
        argus = " ""&path_java_exe.java.exe"" -jar
                ""&path_tau_exe.TauArgus.jar""  
                ""&path_arb..arb""    
                ""&path_tauargus_log..txt"" ";  
        call system (path);    
        call system (argus);       
    run;        
%mend call_tauargus;

%call_tauargus(%str(C:\Program Files %(x86%)\TauArgus\),    
	       %str(C:\Program Files %(x86%)\Java\jre7\bin\),   
	       %str(C:\Temp\test_batch),   
	       %str(C:\Temp\test_log)); 
</code></pre>

The four arguments of `%call_tauargus()` are just examples and have to be adapted to your own settings before you call the little macro above. In the order listed above they describe where to find the **tauArgus** version, the **Java** version, the name of the batch file and the name of the log file.

## How can I call tauArgus from R?

At least version `0.22.4` of **sdcTable** is required. Function `createArgusInput()` allows to create batch-files suitable as input for tauArgus while `runArgusBatchFile()` can be used to run a batch-file directly from **R**. For detailed instructions, have a look at the corresponding help-pages in **sdcTable**.

## How should the paths look like in tauArgus?

## How to make a proper Bugreport?
   - where to file?
   - what is expected? (e.g a minimal reproducable example)
   - valid title
   - used software packages and versions...

## How can I contribute?
***


