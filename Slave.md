# Test slave
We want the test slave to pull the build/testing images from a repository. That way we can do updates on our images from anywhere and the test slave always uses the latest version.  

The slave container has access to the hosts docker socket, so it can launch test containers on the host.

## Configuring Test slave

Open Jenkins and go to Manage Jenkins > Manage Nodes > New Node  
Give it a name, select dumb slave and click OK.

In the configuration page:
* Set remote root directory to /var/jenkins_home
* Give it a label
* Usage: Only build jobs with label restrictions matching this node
* Launch method: Launch slave agents on Unix machines via SSH
* Save

Now the test slave is ready and can be used in a project.
