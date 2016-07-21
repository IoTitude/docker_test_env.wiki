# Portal project
This project has two items: Build and Robot testing.

* Go to jenkins and create a new item named Build.
* Select Restrict where this project can be run and use the label you gave while creating the slave.  
* Add build step
* Execute shell
```shell
echo "Build starting..."
docker pull iotitude/portal_test # Pulls the latest portal image if it is not already latest
docker pull iotitude/baasbox_test # Pulls the latest Baasbox image with mock data
docker run -d --name=testbbox -p 9000:9000 iotitude/baasbox_test # Runs Baasbox in a container named testbbox
docker run -d --name=testportal -p 3000:3000 iotitude/portal_test # Runs Portal in a container named testportal
```
Save and create a new item named Robot.
* Select Restrict where this project can be run and use the label you gave while creating the slave.  
* Build Triggers: Build after other projects are built: Build.
* Add build step
* Execute shell
```shell
set +e # Set the script to not stop on error
rm -R /var/jenkins_home/volume # Deletes old test results if they exist
docker pull iotitude/firefox_portal_test # Pulls the latest version of firefox_portal_test image
set -e
docker run --rm --name=portaltester --net host --volumes-from jenkins_jenkinsdata_1 iotitude/firefox_portal_test # Run the firefox test image in a container named tb and give it volumes from the jenkins-data container
```
* Add post-build action
* Publish Robot Framework test results (Needs Robot Framework plugin)
* Directory of Robot output: /var/jenkins_home/volume
* Save
