[Rayo Load Tests](https://github.com/rayo/rayo-load-tests) is a project hosted at Github that can be used to load testing a Rayo based deployment. The project does use [The Grinder](grinder.sourceforge.net), a wonderful load testing framework based in Jython and which makes really easy to automate load testing.

### Jenkins Load Testing

Our load testing suite runs from our [Jenkins box](http://ci.voxeolabs.net). Jenkins does have a plug-in for The Grinder which shows very nice graphics for each load test execution. That way it is very easy to compare performance across different builds. 

![See an example here](http://ci.voxeolabs.net/jenkins/job/Rayo%20Load%20Tests/lastSuccessfulBuild/grinder/)

### Creating a Test Script

In The Grinder you create load test scripts using Python. We have taken a very pragmatic approach with regards load testing. We could have created our load test scripts from scratch. But we already had a very large set of [functional tests](http://www.github.com/rayo/rayo-functional-tests) available. So instead we choose to implement a simple script that will run a specific functional test designed for load testing. This is possible because The Grinder includes by default support for executing JUnit tests, so in fact this is a very simple task.

[Here](https://github.com/rayo/rayo-load-tests/blob/master/rayo-load-tests.py) you can find the Python script that executes the load test which is no more than 90 lines long. This test will execute [this load test](https://github.com/rayo/rayo-functional-tests/blob/develop/src/test/java/com/rayo/functional/load/LoadTest.java) which basically executes a few Rayo operations like Input, Output or Record. 

To configure the behaviour of the load testing framework you only have to edit the [grinder.properties](https://github.com/rayo/rayo-load-tests/blob/master/grinder.properties) configuration file. On this file you can easily set up the number of concurrent threads that will execute the functional test as well as the number of test executions that each thread will execute. Like for example you can create 100 threads and make each of these threads to run 300 executions of that functional test. 

And that is it. If you want stress your own Rayo setup then you should already have all the available pieces. Note that you can also easily modify the Python script to run multiple functional tests or just modify the functional test used for load testing to run a completely different and more complex scenario if you wish. There is plenty of possibilities!