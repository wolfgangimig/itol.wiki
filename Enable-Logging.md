* Close Outlook

* Copy file  [logging.properties](https://github.com/wolfgangimig/itol/raw/master/itol/deploy/utils/logging.properties) into the installation directory



        "C:\Users\yourname\AppData\Local\Issue Tracker Addin for Microsoft Outlook\app"


* Edit `logging.properties`, enter a valid file name in an existing directory:


        java.util.logging.FileHandler.pattern = d:/temp/log/issuetracker.log


* Open a command prompt window in directory:


        "C:\Users\yourname\AppData\Local\Issue Tracker Addin for Microsoft Outlook"


* Execute 


        "Issue Tracker Addin for Microsoft Outlook.exe" /Debug



* Start Outlook
* Reproduce the problem.
* Information about the problem should be found in the log file and maybe in the command window.
