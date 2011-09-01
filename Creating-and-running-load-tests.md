[Tropo Load Test](https://github.com/mpermar/tropo-load-test) is a project hosted at Github that can be used to load testing a Tropo based deployment. The project does use [Apache JMeter](http://jakarta.apache.org/jmeter) which automates and provides all the load testing features and it is tightly integrated with our [Hudson box](http://hudson.voxeolabs.com) thanks to the [Apache Maven JMeter Plugin](http://wiki.apache.org/jakarta-jmeter/JMeterMavenPlugin) and [Hudson/Jenkins' Performance Plugin](http://wiki.hudson-ci.org/display/HUDSON/Performance+Plugin). 

We have made this project Open Source so you can check all the [Maven configuration](https://github.com/mpermar/tropo-load-test/blob/master/pom.xml) details and get the integration up and running very quickly. In this document, I'll go through the current setup and how it can be leveraged to create complex load testing scenarios. First of all, lets look at Hudson. 

### Hudson Load Testing

Within our [Hudson box](http://hudson.voxeolabs.com) a new build reflect the status of the load tests:

![Hudson 1](https://github.com/mpermar/tropo-load-test/blob/master/images/load1.png?raw=true)

You can click on the build link to get access to the build details. Within that page, you will find now a couple of charts that show the results of the load tests:

![Hudson 2](https://github.com/mpermar/tropo-load-test/blob/master/images/load2.png?raw=true)

Finally, clicking on the build link and then on Performance Report, you will get access to the actual load tests numeric results:

![Hudson 3](https://github.com/mpermar/tropo-load-test/blob/master/images/load3.png?raw=true)

### Creating a Test Script

Basically, what Hudson does when a Load Test build is triggered is to load the testing script specified by JMeter (will come back to this a little bit later) and run it. The load testing script is simply a tiny bash script that launches all the tests that need to be executed. As JMeter is running this script, JMeter will take care of handling all the timing and counting needed to track the performance of each build. 

To make things simpler, instead of handcrafting our own tests, normally the load testing script will just invoke some of our [Functional Fests](https://github.com/tropo/tropo2_functional_tester). These has a few advantages:

   - The functional tests have a simple output. It does work or not. So it is easy to detect when something has failed. 
   - The functional tests are already written.
   - By exercising the functional tests we are exercising the whole Tropo stack including the client application, in this case [Punchblock](https://github.com/tropo/punchblock).

Here you can find a [sample](https://github.com/mpermar/tropo-load-test/blob/master/scripts/script.sh) load testing script file:

```bash
#!/bin/bash
[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM funct
export TROPO1_DRB_PORT=$2
export TROPO2_JID=$3
export TROPO2_SIP_URI=$4
echo "Using DRB port: $TROPO1_DRB_PORT"
echo "Connecting with jid $TROPO2_JID"
echo "Pitching to $TROPO2_SIP_URI"
echo "starting load test"
cd $1
echo "Launching rvm"
rvm use ruby-1.8.7
bundle exec rspec spec/tropo2-say_spec.rb -e "Should say something with TTS"
bundle exec rspec spec/tropo2-ask_spec.rb -e "Should ask something with ASR and get the utterance back"
bundle exec rspec spec/tropo2-say_spec.rb -e "Should say an audio URL and hangup"
exit
```

The script file receives four parameters:

   1. The directory of the Tropo Functional Tests. That's the place from where the tests will be run.
   2. The DRB port used for each test (JMeter will use a different DRB port per each spawned thread).
   3. The JID user to log in (JMeter will use a different jid per each spawned thread).
   4. The Tropo 1 SIP Uri.

So basically each script runs a set of functional tests and sets a few environment parameters before loading the test. JMeter will run tons of scripts simultaneously, so it needs to use different parameters like the DRB port so the parallel tests do not enter on any conflicts. But as you see in the script, the configuration is really easy. 

### The JMeter plugin

JMeter does not have any support for running shell scripts. However, in JMeter there is the concept of a [Java Request Sampler](http://jakarta.apache.org/jmeter/usermanual/component_reference.html#Java_Request) that lets the developer to run and meter any arbitrary Java code. So what we did is to create a special Java Sampler that runs the script that we have seen above. You can find the source code of the sampler in the [RSpecSamplerClient](https://github.com/mpermar/tropo-load-test/blob/master/src/main/java/com/tropo/jmeter/harness/RspecSamplerClient.java) class. 

To add this sampler to JMeter, you need to copy it to JMeter's lib/extras folder. The sampler will then be available to be used from JMeter's user interface. 

### Creating and Running a Load Test from JMeter

Ok, so now we have seen that the load tests are run automatically by Hudson and that each of those load tests will basically spawn a number of threads that will execute a script containing functional tests and using different environment parameters. JMeter simulates load from many users by launching tons of different threads that will run these functional tests in parallel. 

But, lets imagine now that you want to create your own load tests. How can you do it? As you will see, it is very easy. Load tests in JMeter are created from JMeter's user interface. The only thing you have to do is to cd into the JMeter's bin folder and run: ./jmeter

Then you only need to create a test plan (you can follow any of the JMeter's [help material](http://jakarta.apache.org/jmeter/usermanual/index.html) to learn how). After creating your test plan, you will end up with a .jmx file like [the one used by our Hudson build](https://github.com/mpermar/tropo-load-test/blob/master/src/test/jmeter/tropo-load-test.jmx). Visually you can see how it looks like here:

![JMeter](https://github.com/mpermar/tropo-load-test/blob/master/images/load4.png?raw=true)

I have also uploaded a video to Vimeo showing this process. [Check it out here](http://vimeo.com/26583835). The video is password protected.  the password is: *thisisozone*.