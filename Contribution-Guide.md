# How to contribute

- fork
- clone fork
- If you want to work on TANGO 9 LTS, switch to tango-9-lts branch: `git checkout tango-9-lts`
- start a new branch for your contribution and switch to the new branch `git checkout -b my-contrib`
- do changes:
  1. increment version (patch or minor)
  2. update ReleaseNotes - add reasonable description of the changes
  3. do your stuff 
- commit&push
- create pull request


# To update forked repo localy

Before submitting a new pull request

- git fetch upstream
- git rebase upstream/master

_OR_

- git pull --rebase upstream master

You can have a look at this page to get more details on how to fork and submit a Pull Request: https://gist.github.com/Chaser324/ce0505fbed06b947d962

__PLEASE PROVIDE TEST CASES FOR YOUR CONTRIBUTION__

Read next section for setting up Test Driven Development environment.

# Set up development environment

In this section we will guide you through setting up development environment as this is essential for major contributions. We use [CLion](http://www.jetbrains.com/clion) to develop cppTango therefore all the screenshots present it and obiously configuration steps may vary in case of other IDE.

## Required software

To be able to compile cppTango the following libraries are required:

 - omniidl libomniorb4-dev libcos4-dev libomnithread3-dev 
 - libzmq3-dev
 - tango-idl
 
The later must be installed from [git repository](https://github.com/tango-controls/tango-idl) 

cppTango uses [docker](https://www.docker.com/) containers to simplify test driven development. To run these containers you will need docker engine set up and running on your machine: [how to...](https://docs.docker.com/engine/installation/)

## Set up cppTango project

This one is quite simple: clone this repository; open CLion and point it `CMakeLists.txt` in the root folder of the project: 

![CLion](images/clion.png)

CLion will automatically run CMake: see 1

CMake build files will be stored under _cmake-build-debug_ folder (2)

Once CLion finishes with CMake a bunch of runnable targets will appear, see 3. __TIP__ start typing to filter the targets. 

## Start tango docker containers

cppTango shipped with `start-tango` target. It starts Tango docker containers and runs `conf_devtest` which is a program that populates Tango DB.
Typical output looks like this:

![start_tango_messages](images/start_tango_messages.png)

__NOTE__ for the first time CLion will compile everything and the actual output will be much longer

`conf_devtest` requires the following arguments:

```
DevTest/test
test/debian8/10
test/debian8/11
test/debian8/12
debian8_alias
debian8_attr_alias
test/fwd_debian8/10
test2/debian8/20
```

Success output from `conf_devtest`:

![start_tango_conf_devtest](images/start_tango_messages1.png)

Now you have fully functional Tango environment running in the docker containers (`TANGO_HOST=172.17.0.3:10000`). To explore, for instance Tango DB, use [Jive](http://jive.readthedocs.io/en/latest/?badge=latest)

## Running single test

To run single test it must be first set up properly. _Run_ -> _Edit Configurations..._ ->

![test_setup](images/test_setup.png)

For _cxx_ tests the program arguments must be

> --device1=test/debian8/10
  --device2=test/debian8/11
  --device3=test/debian8/12
  --device20=test2/debian8/20
  --fwd_device=test/fwd_debian8/10
  --loop=1
  --fulldsname=DevTest/test
  --serverhost=<YOUR_HOST>
  --clienthost=<YOUR_HOST>
  --serverversion=5
  --docurl=http://www.tango-controls.org
  --devtype=TestDevice
  --dbserver=sys/database/2
  --outpath=/tmp/
  --refpath=<YOUR_PATH_TO_CPP_TANGO>/cppTango/test/cpp_test_suite/new_tests/out
  --loglevel=0
  --dsloglevel=5
  --suiteloop=1
  --devicealias=debian8_alias
  --attributealias=debian8_attr_alias
  --verbose=true

Replace `--serverhost=<YOUR_HOST>`, `--clienthost=<YOUR_HOST>` and `--refpath=<YOUR_PATH_TO_CPP_TANGO>` the rest is the same.

To run _old_test_ (`cppTango/test/cpp_test_suite/old_tests`) most of the time you just need to provide one argument (test device) and TANGO_HOST:

![test_setup_old](images/test_setup_old.png)

__NOTE__ environment variables can be copy-n-pasted using corresponding buttons

__TIP__ you can define default configuration, for instance TANGO_HOST:

![test_setup_default](images/test_setup_default.png)

## Stop tango containers 

To stop Tango docker containers run `stop-tango`. Typical output:

![stop_tango](images/stop_tango.png)

__NOTE__ red popup box indicates that there was no executable selected for this target. This is perfectly fine in this case.