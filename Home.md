# Welcome to the JenkinsGithub wiki! 
Setup currently for Windows only. Tutorial to get Jenkins up and running and connected to Github. Specifically, it sets up Matlab to run tests for code in specified branches of a project. Here I set up Jenkins to build the project on the "test" branch every day at 12:00am for the CERR Github project.

So if a contributor for CERR wants to push some edits to the project, they would push to the testing branch and never touch the master. Everyday, Jenkins will run its tests on the code in the testing branch, and if successful will merge to master, else fail.

#### How does a contributor deal with pushing now?

Its rather simple. Just fetch any new branches. Checkout the testing branch. commit and push any changes to that branch. Check email the next day to see if merge to master failed, fix code to pass tests, re-push code.

## Prerequisites
* Matlab installed
* Git installed with git.exe in path
* JDK would be useful

## Installation

Will be included later on based upon use of Apache server or Jenkins server.

## Set-up Jenkins

#### Configure Global Security
To set up Jenkins security go to "Manage Jenkins", then "Configure Global Security". From here set the security settings as desired. For basic security, simply select "Enable security" and "Jenkins’ own user database". Then select the type of authorization. This allows users to be created with a certain degree of authority (Users located in "People" tab). For greater security, implement the methods shown [here](https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup) and [here](https://wiki.jenkins-ci.org/display/JENKINS/Securing+Jenkins).

<img src="https://raw.githubusercontent.com/nthakur34/JenkinsGithub/master/security.png" width = "500">

#### Install Plugins
There are plenty of plugins to choose from but for basic operation, only the "git plugin" is needed. Simply search for available plugins in the "Manage Plugins" section. Other useful plugins include the "xunit plugin" for xunit test results or "TAP plugin" for TAP test results which tend to be more comprehensive.

#### Configure Settings
head to "Manage Jenkins" >>> "Configure System". Under "Jenkins Location" input the System admin e-mail address. Under "Git" enter the "Path to Git executable" as the location of git.exe on your machine. If you aren't sure where it is, open up a command prompt window and type "git --version" then "where git.exe" to have the location returned to you. 

<img src="https://raw.githubusercontent.com/nthakur34/JenkinsGithub/master/git.png" width = "650">

Also it might be beneficial to avoid using folder or file names with spaces. There may be issues with using 
"C:\'Program Files'\matlab" in your path over "C:\Progra~1\matlab" or Progra~2 for Program Files (x86). However, I haven't had any problems with spaces in Jenkins, rather on other applications such as Tomcat.

Next, under "Git Plugin", enter your user.name and user.email that should be configured already. After this, you're ready to create a Jenkins testing program!

#### Create Jenkins Project
Create a New Item from the side bar and give it a name. Now select "Freestyle project". Afterwords, configure your project.

1. Select "Github Project" under Description box, and enter the Github project URL, e.g. https://github.com/user/project

<img src="https://raw.githubusercontent.com/nthakur34/JenkinsGithub/master/project.png" width = "750">

2. Select Git as the Source Code Management with the repository URL (https://github.com/user/project.git). Add the branch you want to build to. In our case we use the  "test" branch, so type "*/test".

3. Under that same section, add an additional behavior, "Merge before build". Set the name of the repository (usually 'origin'), and the branch to merge to (in this case 'master'). Leave the rest with the default settings.

<img src="https://raw.githubusercontent.com/nthakur34/JenkinsGithub/master/merge.png" width = "750">

4. next add the Build Trigger. In our case we would build periodically. Select the question mark next to the schedule box to properly understand scheduling syntax. To set as 12:00am daily, type "0 0 * * \*" into the box.<sup>**(1)**</sup>     **(More info at end of page)**

5. Now add a Post-build action. Select "Git Publisher" and the options, "Publish Only if build Succeeds" and "Merge Results". Then add "master" as the "Branch to Push". Then "origin" as the "Target remote name"

<img src="https://raw.githubusercontent.com/nthakur34/JenkinsGithub/master/publish.png" width = "750">

6. the Build step is explained below in its own section.

7. Add any other actions you want! Add xunit steps to the Build or TAP settings in the Pos-Build. It may also be wise to add E-mail notifications for failed builds

#### Build Step

First off, make sure that your project is under the main MATLAB directory where projects tend to be created. Then it would be wise to test if matlab works properly from the command prompt. Issues are likely to arise since your machine is different from mine but here is an example of what a command on mine looks like after selecting "Execute Windows Batch command":

<img src="https://raw.githubusercontent.com/nthakur34/JenkinsGithub/master/batch.png" width = "750">

`start /wait matlab -nodesktop -nosplash -minimize -wait -r "addpath(genpath('C:\Users\username\Documents\Matlab\Test')); test2" -logfile unittestlog.txt`

`set output=%errorlevel%`

`MORE unittestlog.txt`

`EXIT %output%`

I set a starting command which opens matlab without the entire IDE, waits for it to load, then performs the function in parenthesis. In this case I add a folder with its sub-directories to the path. My example has it named as "Test" but it should be replaced by "CERR". after the semi-colon, the script name can be run directly (in this case, test2). The logfile is used to obtain Matlab output because Jenkins on windows makes this difficult , while the output is set as the error level. an error level of zero means the testing scripts ended without an error, while any number greater signifies a failure. The Matlab function is expected to return the proper value however, so tests should be thorough and correct.<sup>**(2)**</sup>

***

##### Additional Info

1. However, if we were to organize testing scripts so for example we have x scripts that run 10*x tests, it may be easier to type "H 0 * * *" or "H H * * *", which would run the tests evenly from 12:00 to 12:59am or 12:00am to 11:59am to lighten the load on the system. Of course this isn't required or even necessary for the CERR project, but may become important in the case of massive growth.

2. Many errors may occur during the build step. Matlab could have licensing issues through Jenkins. and a -c flag would need to be added and directed to the correct license. It may also simply not work, so `matlab` in the command prompt might need to be replace with the entire path `C:\blabla\matlab`. Of course, there could be many different issues that are beyond the scope of this tutorial. reading the console log in Jenkins can give you an idea of what's wrong however. For example, if the build always fails because Matlab won't start, it may be better to install a Tomcat Apache server and set it up to run Jenkins. Here are some excellent [instructions on Mathworks](http://www.mathworks.com/matlabcentral/answers/239375#answer_191229).