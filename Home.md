# Welcome to the JenkinsGithub wiki! 
Setup currently for Windows only. Tutorial to get Jenkins up and running and connected to Github. Specifically, it sets up Matlab to run tests for code in specified branches of a project. Here i set up Jenkins to build the project on the "test" branch every day at 12:00am.

## Prerequisites
* Matlab installed
* Git installed with git.exe in path

## Installation

Will be included later on based upon use of Apache server or Jenkins server.

## Set-up Jenkins

#### Configure Global Security
To set up Jenkins security go to "Manage Jenkins", then "Configure Global Security". From here set the security settings as desired. For basic security, simply select "Enable security" and "Jenkins’ own user database". Then select the type of authorization. This allows users to be created with a certain degree of authority (Users located in "People" tab). For greater security, implement the methods shown [here](https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup) and [here](https://wiki.jenkins-ci.org/display/JENKINS/Securing+Jenkins).

#### Install Plugins
There are plenty of plugins to choose from but for basic operation, only the "git plugin" is needed. Simply search for available plugins in the "Manage Plugins" section. Other useful plugins include the "xunit plugin" for xunit test results or "TAP plugin" for TAP test results which tend to be more comprehensive.

#### Configure Settings
head to "Manage Jenkins" >>> "Configure System". Under "Jenkins Location" input the System admin e-mail address. Under "Git" enter the "Path to Git executable" as the location of git.exe on your machine. If you aren't sure where it is, open up a command prompt window and type "git --version" then "where git.exe" to have the location returned to you. 

Also it might be beneficial to avoid using folder or file names with spaces. There may be issues with using 
"C:\'Program Files'\matlab" in your path over "C:\Progra~1\matlab" or Progra~2 for Program Files (x86). However, I haven't had any problems with spaces in Jenkins, rather on other applications such as Tomcat.

Next, under "Git Plugin", enter your user.name and user.email that should be configured already. After this, you're ready to create a Jenkins testing program!

#### Create Jenkins Project
Create a New Item from the side bar and give it a name. Now select "Freestyle project". Afterwords, configure your project.

1. Select "Github Project" under Description box, and enter the Github project URL, e.g. https://github.com/user/project

2. Select Git as the Source Code Management with the repository URL (https://github.com/user/project.git). Add the branch you want to build to. In our case we use the  "test" branch, so type "*/test".

3. Under that same section, add an additional behavior, "Merge before build". Set the name of the repository (usually 'origin'), and the branch to merge to (in this case 'master'). Leave the rest with the default settings.

4. next add the Build Trigger. In our case we would build periodically. Select the question mark next to the schedule box to properly understand scheduling syntax. To set as 12:00am daily, type "0 0 * * \*" into the box. However, if we were to organize testing scripts so for example we have x scripts that run 10*x tests, it may be easier to type "H 0 * * *" or "H H * * *", which would run the tests evenly from 12:00 to 12:59am or 12:00am to 11:59am to lighten the load on the system. Of course this isn't required or even necessary for the CERR project, but may become important in the case of massive growth.
