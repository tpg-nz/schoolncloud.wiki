# Setting up TPG devopers' machine for SchoolnCloud Serverless project development

***

## Overview
This setup guide will present the steps needed to have the needed software installed and configured to develop front-end, middle-ware and back-end for SchoolnCloud project.
Follow the next sections that will have three installation guides to be followed: general setup, front-end setup, and middle-ware setup. The general setup section is for the common software used in front-end, middle-ware and back-end. 

***

## General Setup 
Follow the steps below to have your laptop configured with general used software:
1. Install choco using the following in your command line (run as administrator):
`@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`

2. Upgrade your choco with the following command in the command line:
`choco upgrade chocolatey`

3. Install Amazon Corretto Java 8:
`choco install corretto8jdk -y`

4. Install IntelliJ IDEA:
`choco install intellijidea-community -y`

5. Installing Lombok plugin on IntelliJ IDEA:
`CTRL+ALT+S->Plugins->Search for 'Lombok'->Install`, then restart IDE

6. Enabling annotation processing on IntelliJ IDEA:
`CTRL+ALT+S -> Build, Executions, Deployment -> Annotation Processors -> Enable annotation processing`

7. Install Mysql using command line:
`choco install mysql -y`

8. Install Cmder command line tool with integrated git client:
`choco install cmder -y`

9. Install Docker Desktop (can take long time):
`choco install docker-desktop -y`
if choco command above failed, then download and install from:
`[Docker Installer](https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe)`

## Front-end Setup 
Follow the steps below to have your laptop configured with front-end used software:
1. Install nodejs using command line:
`choco install nodejs`

2. Install Java JHipster tool: 
`npm install -g generator-jhipster`

## Middle-ware Setup
Follow the steps below to have your laptop configured with back-end used software:

1. Install AWS CLI:
`choco install awscli -y`

2. Configure the AWS CLI:
Get your credentials.csv file, then run:
`aws configure`
provide your credential information, for example:
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE                         # Enter your access key
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY # Enter your secret key
Default region name [None]: ap-southeast-2                             # Example regions: us-east-1, ap-east-1, eu-central-1, sa-east-1
Default output format [None]: json                                     # Or 'text'

3. Installing the AWS Toolkit for JetBrains, follow steps on the following web-site:
`[AWS Toolkit for JetBrains](https://docs.aws.amazon.com/toolkit-for-jetbrains/latest/userguide/setup-toolkit.html)`



