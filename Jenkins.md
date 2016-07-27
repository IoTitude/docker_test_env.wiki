# Jenkins

## Plugins used (Dependencies and default plugins not listed)
* [Build Pipeline Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Build+Pipeline+Plugin)
* [Folders Plugin](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin)
* [Robot Framework Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Robot+Framework+Plugin)
* [SSH Slaves Plugin](http://wiki.jenkins-ci.org/display/JENKINS/SSH+Slaves+plugin)
* [Github Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Plugin)

## View Robot Framework results in Jenkins
Run this in Jenkins Script Console to get Robot Framework output files working:
```
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP","sandbox allow-scripts; default-src 'none'; img-src 'self' data: ; style-src 'self' 'unsafe-inline' data: ; script-src 'self' 'unsafe-inline' 'unsafe-eval' ;")
```

## Github Webhook build trigger
* Add a Github project repository to Jenkins build job

* Select Git in Source Code Management and enter a repository URL

* Create and add github credentials

* You can specify a branch to track. Leaving it empty means all branches are tracked.

* Build when a change is pushed to GitHub
    * Build event is triggered when a change is made in the repository specified above.

Go to Jenkins System configuration > GitHub
* Add GitHub Server
* Add GitHub Credentials
* Manage hooks

Then open the project Github repository
* Settings > Webhooks & Services > Add service Jenkins (Github)
* http://JENKINSURL:PORT/github-webhook/

## Project folder and Pipeline

* Jenkins > New Item
* Name the item and select Folder
* Optionally set Display name and Health Metrics
* Go to a job and select Move to folder
* Open the folder and click the '+' button to add a view
* Name the view and select Build Pipeline View
* Layout: Based on upstream/downstream relationship
* Select the initial job that starts the downstream pipeline