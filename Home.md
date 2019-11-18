Welcome to the RRS-ADF-DCOP wiki!

RRS-ADF-DCOP is an extension of RoboCupRescue Simulation(RRS) and RRS-ADF, that provides an environment to utilize any DCOP algorithm on RRS.
If you need more details except for how to use, refer to [our TDP on RoboCup 2019](https://sourceforge.net/projects/roborescue/files/competitions/2019-RSL/infra/).

# How to Use
## Installation
1. Install the [SERVER](https://github.com/roborescue/rcrs-server) and [RRS-ADF-SAMPLE](https://github.com/roborescue/rcrs-adf-sample) like the following file tree:
```
- WORKING_DIR (e.g. $HOME/Desktop/)
    +- SERVER
    +- RRS-ADF-SAMPLE
```

2. Download this extension from GitHub.
```sh
$ cd WORKING_DIR
$ git clone https://github.com/uiiaoo/rrs-adf-dcop.git
```

3. Build it.
```sh
$ cd rrs-adf-dcop
$ gradle build
```

4. Put the extension on the SERVER and RRS-ADF-SAMPLE.
```sh
$ cd build/libs
$ cp rrs-adf-dcop.jar WORKING_DIR/SERVER/jars
$ cp rrs-adf-dcop.jar WORKING_DIR/RRS-ADF-SAMPLE/library
```