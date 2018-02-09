Sometimes things just don't work. Here are some generic insights on how to start investigation.

# Check requirements

First of all, if you are using Botium in Docker mode, please make sure that you have docker and docker-compose installed and working, and that the docker-compose executable is in the path (or set the DOCKERCOMPOSEPATH capability).

# Enable Logging

Botium uses the great [Debug library](https://github.com/visionmedia/debug) for logging and debugging purposes. Console output can be enabled by setting an environment variable before starting the Botium session:

* _export DEBUG=botium*_ to enable Botium logging
* _export DEBUG=_ to disable Botium logging

Please lookup [Debug library documentation](https://github.com/visionmedia/debug) for details.

There should be pretty detailed output in the console now.

# Additional logfiles

When running docker containers, Botium logs the output into seperate logfiles. In the "botiumwork"-directory, for each run, there is a temporary work directory created, where all artifacts, logfiles etc are places. Usually, this directory is cleaned by Botium after finishing work, but sometimes it can be useful to keep the files for investigation. Setting the **CLEANUPTEMPDIR**-capability to "false" prevents the cleanup.

# Getting help

You can always file an [Issue](https://github.com/codeforequity-at/botium-core/issues). Please make sure:
* to provide the Botium configuration (in code, or attach the testmybot.json file) in the issue
* to enable Logging output (see above) and attach it to the issue as well



