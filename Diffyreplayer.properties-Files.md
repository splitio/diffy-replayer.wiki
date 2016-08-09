Here the basic configuration for diffy replayer is set.

Given that at least at Split.IO we needed different configurations depending on the environment (Staging, Prod, Dev, etc) diffy-replayer uses the environment variable _**ENVIRONMENT**_ for loading the properties file.  

The properties file that will be loaded is: _**diffyreplayer.properties.{ENVIRONMENT}**_. By default, if not ENVIRONMENT variable is set, Diffy Replayer will load the properties file _**diffyreplayer.properties.dev**_.  

An example of the properties can be found [here](https://github.com/splitio/diffy-replayer/blob/master/src/main/resources/diffyreplayer.properties.dev):
```
# Number of concurrent replays that can happen concurrently, more requests than this get discarded.
DIFFY_THREAD_POOL=10

# Between 0 and 1
DIFFY_LOW_RATE=0.01
DIFFY_MEDIUM_RATE=0.2
DIFFY_HIGH_RATE=0.5

# Empty means diffy replayer is disabled
DIFFY_URL=http://where.diffy.is:8888

# File that contains the regular expressions used to parse the api URIS.
PATTERN_FILE=diffyreplayer.patterns
```

* The only mandatory property is _**DIFFY_URL**_. If this property is not set, Diffy Replayer is disabled.  
* _**DIFFY_THREAD_POOL**_ caps the amount of concurrent requests that Diffy executes.
* _**DIFFY_LOW|MEDIUM|HIGH_RATE**_ are used for the [DiffyReplayerConditions](https://github.com/splitio/diffy-replayer/blob/master/src/main/java/io/split/diffyreplayer/condition/DiffyReplayerCondition.java). More info on [this WIKI](https://github.com/splitio/diffy-replayer/wiki/DiffyReplay-Annotation).
* _**PATTERN_FILE**_ is where the regular expressions are set. More info on [this WIKI](https://github.com/splitio/diffy-replayer/wiki/Pattern-File).
