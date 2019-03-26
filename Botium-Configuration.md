This section describes how to configure Botium. There are two configuration concepts:

**Capabilities** are similar to the "DesiredCapabilities" as used in Selenium and Appium: they describe in what context a Chatbot runs (or should run) and how Botium can connect to it. 

**Sources** describe where Botium can pull the Chatbot container to run. Depending on the operation mode the Chatbot container is required or not.

Botium supports handing over custom **Environment** variables to a Chatbot container (depending on the operation mode, of course).

# Configuration Source

Botium reads configuration from several configuration sources:

* In case a file "botium.json" exists in the current directory, this file is read, the file format is as described [here](The-Botium-CLI#botium-capabilities-configuration).
* In case a file "botium.local.json" exists in the current directory, this file is read (can be used to extract sensitive information out of the botium.json file and should be added to .gitignore)
* In case the environment variable "BOTIUM_CONFIG" points to a file, this file is read, the file format is as described [here](The-Botium-CLI#botium-capabilities-configuration).
* Environment variables "BOTIUM_capability name" / "BOTIUM_source setting name" / "BOTIUM_ENV_<env name>" are read and considered
* Settings handed over to the BotDriver via the API have highest priority

Every step overwrites the configuration from the previous step.

_When using Botium in continuous build / testing / deployment environment, it is generally advised to not include passwords or other secrets in the configuration files, but handing it over with environment variables_

# Capabilities

Depending on the given capabilities, Botium selects a technology how to connect to a Chatbot ("operation mode"). This section describes the supported capability settings, wether they are required or optional, and the default values. There are [sample projects](https://github.com/codeforequity-at/botium-core/tree/master/samples) available showing the capabilities and the combinations in action.

## Generic Capabilities

Those capabilities apply to all Chatbot types in all operation modes.

### PROJECTNAME
_Default: "defaultproject"_

Obviously, the name of the chatbot project. This will be shown in logfiles and reports.

### TEMPDIR
_Default: "botiumwork"_

The working directory for Botium (relative or absolute). For each session there will be a separate unique working directory created in this directory. It will be created if it doesn't exist.

### CLEANUPTEMPDIR
_Default: "true"_

Botium will remove the unique working directory after each session, including all created logfiles and docker containers. In case Botium or a Chatbot doesn't work as expected, this value should be changed to "false" to keep the logfiles, making it able to investigate.

### WAITFORBOTTIMEOUT
_Default: "10000" (10 seconds)_

When waiting for a Chatbot response, this is the default timeout (in milliseconds). An error will be thrown if Chatbot doesn't answer in time. This can be overruled when using the Botium API (in case long waiting period is expected).

### BOTIUMGRIDURL and BOTIUMAPITOKEN
Making Botium to connect to a remote service running Botium Grid, using the given API Token.

### SIMULATE_WRITING_SPEED
_Default: "false"_

Simulates human typing speed. Falsy, or ms/keystroke. (Average typing speed is about 290 ms/keystroke)

### SCRIPTING_MEMORYEXPANSION_KEEP_ORIG
_Default: "false"_

Used while reading scripting memory from file. If it is set to true then the original convo will be kept

### CONTAINERMODE *
_Default: "docker"_

This is one of the most important settings, as it defines the Botium operation mode. The valid values are:
* **docker** for running the Chatbot in a Docker environment
* **fbdirect** for accessing the Chatbot already deployed and running in Facebook
* **watson** for accessing the [Watson Conversation service](https://www.ibm.com/watson/services/conversation/)
* ... and some others (see menu on the right side)

## Specific Capabilities

Capabilities which are specific to the operation mode can be found in the menu on the right side.

## Scripting Capabilities

These capabilities are only evaluated if using the [Botium scripting provider](Botium-Scripting).

### SCRIPTING_MATCHING_MODE
_Default: "includeLowerCase"_

Logic to use for comparing the bot response to the utterances:
* **regexp** to use [regular expressions](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
* **include** to do a substring matching
* **includeLowerCase** to do a substring matching (case ignored)

### SCRIPTING_ENABLE_MEMORY
_Default: false_

Enable the [scripting memory](https://github.com/codeforequity-at/botium-core/wiki/Botium-Scripting).

### SCRIPTING_NORMALIZE_TEXT
_Default: true_

All texts can be "normalized" (cleaned by HTML tags, multiple spaces, line breaks etc)

### SCRIPTING_TXT_EOL
_Default: \n_

Line ending character for text files.

### SCRIPTING_XLSX_STARTROW
_Default: 2_

The starting row in the excel sheets to look for convos and utterances. Counting from 1. By default, a header line is expected, which is ignored by Botium.

### SCRIPTING_XLSX_STARTCOL
_Default: 1_

The starting column in the excel sheets to look for convos and utterances. Counting from 1. You can use column letters here as well ("A", "B", ...).

### SCRIPTING_XLSX_SHEETNAMES
Comma separated list for sheetnames to look for convos. By default, all sheets are used.

### SCRIPTING_XLSX_SHEETNAMES_UTTERANCES
Comma separated list for sheetnames to look for utterances. By default, no sheets are used.

### SCRIPTING_XLSX_EOL_SPLIT
_Default: \r_

Line ending character in Excel. You shouldn't change this.

### SCRIPTING_XLSX_EOL_WRITE]
_Default: \r\n_

Line ending character for Botium assertions. You shouldn't change this.

### SCRIPTING_UTTEXPANSION_MODE
_Default: all_

Logic to use for utterances expansion:
* _all_: using all utterances (number of scripts grows exponential)
* _first_: only take first utterance
* _random_: select random utterances (count: see below)

### SCRIPTING_UTTEXPANSION_RANDOM_COUNT
_Default: 1_

Number of utterances to select by random

## Custom Hooks
There are capabilities for running custom Javascript functions or command line programs during Botium script execution.

* CUSTOMHOOK_ONBUILD
* CUSTOMHOOK_ONSTART
* CUSTOMHOOK_ONSTOP
* CUSTOMHOOK_ONCLEAN

If a function object is passed to any of these capabilities, the function fill be executed (with the current container as one and only argument). It should return a Promise to be resolved or rejected on failure.

If a simple string is passed, this string is executed on command line in the directory of the current repository source, "." by default.

# Source

**Sources** describe where Botium can pull the Chatbot container to run. Depending on the operation mode the Chatbot container is required or not. Currently, the Chatbot code can be retrieved from a local directory or from a git repository.

### LOCALPATH
_Default: '.'_

Botium loads the Chatbot code from a local directory. If the Botium client is integrated in the Chatbot code (for example, for running [TestMyBot](https://github.com/codeforequity-at/testmybot) test cases), it should just be ".". In case Botium is integrated into a continuous test pipeline, the directory can be different.

### GITPATH
_Default: git_

The path to the git executable to load. 

### GITURL *

The URL to the git repository (the "git clone" url).

### GITBRANCH
_Default: "master"_

The git branch to checkout.

### GITDIR
_Default: "."_

In case the Chatbot code is not in the root directory of the git repository, this can be changed with this setting - the relative directory within the git repository.

### GITPREPARECMD
After cloning the git repository and checking out, there are often additional commands required to make it functional. For example, for Node.js Chatbots, this typically is something like _"npm install"_.

_Attention: this command runs **before** the application is placed in the docker container, so only installed programs on the host computer can be used_

_Attention 2: on windows computers, only EXE files can be executed directly. Other files should be prefixed with **cmd /c** (for example: "cmd /c npm install"_

# Environment

When running in "docker" mode, Botium can hand over custom environment variables to the Chatbot. This can be used for changing the Chatbots logic or configuration. Examples:
* For Node.js Chatbots, its generally required to set the **NODE_TLS_REJECT_UNAUTHORIZED** environment variable to "0", as the Botium endpoints for the Chatbot SDKs obviously cannot present correct HTTPS certificates.
* **NODE_ENV** environment variable could be set to "botium" to enable customized configuration for a Botium environment.
* **IS_BOTIUM_CONTAINER** environment variable is set to "true" to enable customized handling for a Botium environment.