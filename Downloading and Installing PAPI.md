# Downloading and Installing PAPI


Clone the PAPI repository the first time with the following command:
```
#!bash
git clone https://bitbucket.org/icl/papi.git
```

This creates a complete copy of the papi git repository in a folder called 'papi'.

To make sure your copy is up to date with the repository:

```
#!bash
cd papi
git pull https://bitbucket.org/icl/papi.git
```


To install PAPI on your system:

* Find the section in INSTALL.txt that pertains to your hardware and operating system.
* Follow the directions to install required components and build the PAPI libraries.
* Run the test suite when you are finished to verify that everything went ok. NOTE: Although we make every attempt to get all tests to PASS or SKIP on all platforms, there are occasional instances of FAILures due to excessively tight compliance thresholds or platform idiosyncrasies. Don't panic if one or two tests FAIL. Contact us with complete output and we'll see what we can do.