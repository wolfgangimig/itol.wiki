In order to compile and debug ITOL, go through the following steps.

### Required Development Tools
* [Eclipse](https://eclipse.org/downloads/) IDE for Java Development 
* [GIT](https://git-scm.com/download/win)
* [Gradle Eclipse Plugin](https://marketplace.eclipse.org/content/gradle-sts-integration-eclipse)


### Download ITOL Projects from GitHub.
* Start git-bash.exe
* Choose destination directory, e.g. c:\git
* Clone ITOL by executing git clone https://github.com/wolfgangimig/itol.git
* A directory c:\git\itol should have been created that contains the Java projects
![Git clone ITOL](https://github.com/wolfgangimig/itol/wiki/Developer-Information/git-clone-itol.png)


### Import into Eclipse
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
![Gradle import1](https://github.com/wolfgangimig/itol/wiki/Developer-Information/gradle-import2.png)