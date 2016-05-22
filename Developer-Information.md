In order to compile and debug ITOL, go through the following steps.

## Required Development Tools
* [Eclipse](https://eclipse.org/downloads/) IDE for Java Development 
* [GIT](https://git-scm.com/download/win) (Only command line utility "git-bash" required)
* [Gradle Eclipse Plugin](https://marketplace.eclipse.org/content/gradle-sts-integration-eclipse)
* [WiX Toolset](http://wixtoolset.org/)

## Download ITOL Projects from GitHub.
* Start git-bash.exe
* Choose destination directory, e.g. c:\git
* Clone ITOL by executing git clone https://github.com/wolfgangimig/itol.git
* A directory c:\git\itol should have been created that contains the Java projects

![Git clone ITOL](https://github.com/wolfgangimig/itol/wiki/Developer-Information/git-clone-itol.png)


## Import into Eclipse
* Start Eclipse
* Select a new workspace, e.g. c:\workspace_itol
* Click "Workbench" in the upper right corner
* Click "File - Import..."
* Select "Gradle (STS) Project"

![Gradle import1](https://github.com/wolfgangimig/itol/wiki/Developer-Information/gradle-import1.png)

* "Next >"
* Enter "C:\git\itol\itol-redmine" as "Root folder"
* Click "Build Model"
* Check "itol-redmine"

![Gradle import2](https://github.com/wolfgangimig/itol/wiki/Developer-Information/gradle-import2.png)

* "Finish"

![Gradle import3](https://github.com/wolfgangimig/itol/wiki/Developer-Information/gradle-import3.png)

## Create Debug Configurations
### Run or Debug ITOL
* Select "Run - Run Configurations..."
* Select "Java Application"
* Click the "new" button
* Enter on tab "Main": "Name" = itol-redmine, "Project" = itol-redmine, "Main class" = com.wilutions.redmineaddin.IssueApplication
* Click "Apply"

![run-config1](https://github.com/wolfgangimig/itol/wiki/Developer-Information/run-config1.png)

### Register ITOL
* Click the "copy" button or select "Duplicate" in context menu of "itol-redmine" entry in the left tree view.
* Enter on tab "Main": "Name" = itol-redmine register
* Enter on tab "Arguments": "Program arguments" = /RegisterServer user
* Click "Apply"

![run-config2](https://github.com/wolfgangimig/itol/wiki/Developer-Information/run-config2.png)

### Un-register ITOL
* Click the "copy" button or select "Duplicate" in context menu of "itol-redmine" entry in the left tree view.
* Enter on tab "Main": "Name" = itol-redmine unregister
* Enter on tab "Arguments": "Program arguments" = /UnregisterServer user
* Click "Apply"


### Organize Debug Favorites
* Click drop-down button next to toolbar icon "Debug As...", select "Organize Favorites..."

![Organize debug](https://github.com/wolfgangimig/itol/wiki/Developer-Information/organize-debug.png)

* Add all debug configurations

![Organize debug](https://github.com/wolfgangimig/itol/wiki/Developer-Information/organize-debug2.png)

## Debug ITOL
* Register ITOL by executing configuration "itol-redmine register"

![Organize debug](https://github.com/wolfgangimig/itol/wiki/Developer-Information/debug-register.png)

* Close Outlook
* Execute configuration "itol-redmine"
* Start Outlook
* You should see ITOL's icon in Outlook's toolbar

![Organize debug](https://github.com/wolfgangimig/itol/wiki/Developer-Information/issue-icon.png)

## Create MSI package
* Execute ANT script deploy/deploy.xml in project itol-redmine.

More information about this technique can be found here:
* https://docs.oracle.com/javafx/2/deployment/self-contained-packaging.htm
* https://github.com/wolfgangimig/joa/wiki/How-To:-Create-a-Windows-Installer-MSI-File

