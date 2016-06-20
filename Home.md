# Welcome to the JenkinsGithub wiki! Setup currently for Windows only

## Installation

Will be included later on based on use of Apache server or Jenkins server.

## Set-up Jenkins

#### Configure Global Security
To set up Jenkins security go to "Manage Jenkins", then "Configure Global Security". From here set the security settings as desired. For basic security, simply select "Enable security" and "Jenkins’ own user database". Then select the type of authorization. This allows users to be created with a certain degree of authority. For greater security, implement the methods shown [here](https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup) and [here](https://wiki.jenkins-ci.org/display/JENKINS/Securing+Jenkins).

#### Install Plugins
There are plenty of plugins to choose from but for basic operation, only the "git plugin" is needed. Simply search for available plugins in the "Manage Plugins" section. Other useful plugins include the "xunit plugin" for xunit test results or "TAP plugin" for TAP test results which tend to be more comprehensive