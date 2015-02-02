The packaged Java VM inside ITOL might not trust the HTTPS certificate of your Redmine server. Go through this steps to import the certificate.

* Download [keytool.exe](https://github.com/wolfgangimig/itol/raw/master/itol/deploy/utils/keytool.exe)

* Copy keytool.exe into 


        C:\Users\yourname\AppData\Local\Issue Tracker Addin for Microsoft Outlook\runtime\jre\bin

* Open Command Prompt window and change directory to C:\Users\yourname\AppData\Local\Issue Tracker Addin for Microsoft Outlook\runtime\jre\bin
* Execute 


        keytool.exe -import -file <yourcertificate> -keystore ..\lib\security\cacerts -storepass changeit


