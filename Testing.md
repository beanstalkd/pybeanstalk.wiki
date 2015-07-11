(also see the Makefile for convenience shortcuts: just run 'make test' or make 'test-twisted')

Most of the tests use [Nose](http://nose.readthedocs.org). To run the tests:

* make sure you have prerequisites, ie. Python & beanstalkd & pybeanstalk source & nose installed
* cd to the ```tests``` directory of pybeanstalk package
* check that settings in ```tests.cfg``` match with your system (mainly the path to beanstalkd binary)
* run ```nosetests [testmodule]``` (Nose installs itself in ```bin``` of your system/Python install/virtualenv whatever you're using)

Note: to disable nose log capturing, add ```--nocapture``` and/or ```--nologcapture```

Twisted client tests use Twisted Trial. To run:

* check prerequisites as in above
* cd to the ```tests``` directory of pybeanstalk package
* run ```trial test_Twisted.py```