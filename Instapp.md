## Test project
This example project has three items: Unit-testing, Build and Robot testing.

* Go to jenkins and create a new item named Build.
* Select Restrict where this project can be run and use the label you gave while creating the slave.  
* Add build step
* Execute shell
```shell
echo "Build starting..."
docker pull iotitude/ionic_env # Pulls the latest Instapp image if it is not already latest
docker pull iotitude/baasbox_test # Pulls the latest Baasbox image with mock data
docker run -d --name=testbbox -p 9000:9000 iotitude/baasbox_test # Runs Baasbox in a container named testbbox
docker run -dt --name=testinstapp -p 8100:8100 iotitude/ionic_env # Runs Instapp in a container named testinstapp
```
Save and create a new item named Robot.
* Select Restrict where this project can be run and use the label you gave while creating the slave.  
* Build Triggers: Build after other projects are built: Build.
* Add build step
* Execute shell
```shell
set +e # Set the script to not stop on error
rm -R /var/jenkins_home/volume # Deletes old test results if they exist
docker pull iotitude/firefox_test # Pulls the latest version of firefox test image
set -e
docker run --rm --name=tb --net host --volumes-from r-Jenkins_jenkinsmaster_jenkinsdata_1 iotitude/firefox_test # Run the firefox test image in a container named tb and give it volumes from the jenkins-data container
```
* Add post-build action
* Publish Robot Framework test results (Needs Robot Framework plugin)
* Directory of Robot output: /var/jenkins_home/volume
* Save

Jenkins-master and jenkins-slave use the shared data volume container jenkins-data. It is also given to firefox_test container. That way we can keep the test results after the test container is stopped.

Create a new item named Unit-test.
* Select Restrict where this project can be run and use the label you gave while creating the slave.  
* Add build step
* Execute shell
```shell
set +e # Set the script to not stop on error
rm -R /var/jenkins_home/Karma/karma_results
mkdir /var/jenkins_home/Karma/karma_results
docker pull iotitude/unit_test # Pulls the latest version of unit_test image
set -e
docker run --rm --name=unit_test --volumes-from jenkins_jenkinsdata_1 iotitude/unit_test 
```
* Add post-build action
* Publish JUnit test result report
* Test report XMLs: /var/jenkins_home/Karma/karma_results
* Save


