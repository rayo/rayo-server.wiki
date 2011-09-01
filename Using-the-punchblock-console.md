## Punchblock Console

The punchblock-console is a Ruby application that lets you easily use Rayo, our new XMPP based asynchronous protocol, to communicate with your Tropo 2 Server. 

## Requirements

* The project is available here: [[https://github.com/tropo/punchblock]]
* You need to be running Ruby v1.8.7-p334+ or v1.9.2

## Installation 

Run the following commands:

* git clone git@github.com:tropo/punchblock.git

## Launching the punchblock console

Run:

* cd punchblock
* bundle install
* bin/punchblock-console --help

## Screencast

How Punchblock works:

* Recommend watching in HD/Fullscreen
* [[http://blip.tv/tropo-/introduction-to-punchblock-5268149]]
* Password: punchblockthis!

## Troubleshooting

Some users have had problems with Blink. If you use Blink then do not forget do disable the Proxy and Use Account options.

If still your calls do not reach Prism then chances are there is some port conflicts. Try to check whether port 5061 is open. If it is not then you may try with a different port number to see if that solves the problem.
