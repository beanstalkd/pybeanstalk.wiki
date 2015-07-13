(TL;DR: see the Makefile for convenience shortcuts: you can just run 'nosetests' or 'make test')

Since 1.0rc2, all tests are runnable using [Nose](http://nose.readthedocs.org). To run the tests:

* make sure you have prerequisites, ie. Python & beanstalkd & pybeanstalk source & nose installed
* cd to the pybeanstalk package directory (that contains the 'tests' directory)
* check that settings in ```tests/tests.cfg``` match with your system (mainly the path to beanstalkd binary)
* run ```nosetests [testmodulepath]```, ie. optionally with the path to test module you wish to run.

Note: to disable nose log capturing, add ```--nocapture``` and/or ```--nologcapture```. To add verbosity, add ```-v```.