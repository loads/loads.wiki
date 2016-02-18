# Loads v2 Vision

Right now we are at a point where we have a collection of very useful tools
but lack the glue to make them easy to use. My goal is for us to start moving
forward on changes to loads-broker and loads-web so that we are focussing on
ease of use.

## Future Architecture And Required Knowledge

During the kickoff meeting on Feb. 16 we discussed the possibility of leaning on
Docker as a way to reduce the pain of getting these tools working. This
discussion highlighted the amount of knowledge that will be required of QA
staff and 3rd parties just to get started. Not to mention that the preferred
environment for using the tool at this point is via the command-line.

At a minimum we will be expecting users to be:

* comfortable working in a terminal of some sort
* familiar with Docker and how to install it's related tools
* familiar with AWS and having the proper credentials


## User-friendly Wrappers

I firmly believe that effort needs to be put into writing interactive wrappers
around these tools to push us towards a system where it is literally "start
up, sit back, watch the results". Watching someone use these tools in their
current state is very revealing because it shows how many customized tools
people have created and how normal usage requires a lot of context switching
and copy-and-pasting of output of individual tools.

## Next Steps

I think this project can really proceed forwards in three distinct stages.

### Bug fixes

The first stage is to fix any bugs that are blocking usage. The source of
truthiness for bugs that need to be fixed will be our Waffle board for the
project. That can be found at https://waffle.io/loads/loads. Anything in the
'Ready' column can be considered as ready to work on.

### User-friendly Wrapper

The next step will be making the use of the various loads tool more interactive
by creating a central controller script. This script should be able to

* check to make sure we have existing tools in place
* look for required configuration files
* grab tokens required by services to connect
* provide feedback on the AWS instaces that are created
* log the output of the load test for easy inclusion in BugZilla


### Web-frontend Interface

The final stage is creating a web-based version of the wrapper script described
above. This would mean having a server somewhere that all these tools would be
installed on (protected via Mozilla-approved authorization and authentication
services) and then a web-interface to use the tool.

