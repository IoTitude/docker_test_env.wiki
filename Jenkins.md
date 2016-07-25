# Jenkins
## Build from dockerfiles
This Jenkins setup uses four dockerfiles from IoTitude/Jenkins repository: Jenkins master, slave, data volume and nginx proxy.  

If you want to pre install Jenkins plugins list them in jenkins/jenkins-master/plugins.txt

In Jenkins directory: 
```shell
# Builds images from the dockerfiles. Same as 'docker-compose build'.
make build

# Launch containers. Same as 'docker-compose up -d'.
make run
```
Now you have Jenkins running in containers and accessible at http://localhost/

## Run with Docker-compose
Use docker-compose.yml to run Jenkins from ready docker images. It uses:  
* [iotitude/jenkins-data](https://hub.docker.com/r/iotitude/jenkins-data/)
* [iotitude/jenkins-slave](https://hub.docker.com/r/iotitude/jenkins-slave/)
* [iotitude/jenkins-master](https://hub.docker.com/r/iotitude/jenkins-master/)
* [iotitude/jenkins-nginx](https://hub.docker.com/r/iotitude/jenkins-nginx/)

To launch Jenkins in Rancher, use jenkins/rancher_docker-compose.yml.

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

