## Supported OSs?
  - Build versions are ...

## How can I call tauArgus from SAS?

If you use version `4.1.0` (or higher) of **tauArgus** you can call **tauArgus** with the help of a batch file as follows:  

<pre><code>%macro call_tauargus(path_tau_exe, path_java_exe, path_arb, path_tauargus_log);  
    data _NULL_;  
        path = "cd &path_tau_exe.";  
        argus = " ""&path_java_exe.java.exe"" -jar
                ""&path_tau_exe.TauArgus.exe""  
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

## Why does Output -> Write Batch File... reproduce not all details in tauArgus?

By using the **tauArgus** own function `Write Batch File` you should only get an idea how the proper batch file could look like. Only the standard parameters are represented this way. If you want to set more paramters, you have to write them in the batch file manually. For detailed instructions please have a look in the latest manual **TauManualV4.1**.

## Why do I get no results when using protected cells in tauArgus?

Sometimes optimization problems become infeasible as soon as you change the suppression status from safe (**S**) to protected (**P**). In the little example below the value **10** in the last row should be unsafe (**U**). As long as all other cells are set to **S**, the problem is feasible. But if e.g. the marginal cells are set to **P**, there doesn't exist a solution any longer, because there is no secondary suppression for the **20** in the last column.  
<pre>100 | 50 40 20  
--------------  
 40 | 20 20 --  
 40 | 20 20 --
 30 | 10 -- 20
</pre>
Be aware that in this case the **tauArgus**-window might close without an error-message!

## How to make a proper Bugreport?
   - where to file?
   - what is expected? (e.g a minimal reproducable example)
   - valid title
   - used software packages and versions...

## How can I contribute?






***
