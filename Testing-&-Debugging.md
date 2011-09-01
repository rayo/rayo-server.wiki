## Test Status
Rayo Server provides a test status page on Hudson and can be viewed here:
http://hudson.voxeolabs.com/hudson/job/Rayo/

## Running Tests
* To run all tests: mvn test
* To run a single test: mvn -Dtest=TestClassName test
* To run several tests: mvn -Dtest=Test*ClassNames test

## Debugging
/opt/voxeo/prism/bin/prism run as-debug

This will start the app sever and wait until you attach on port 8000.