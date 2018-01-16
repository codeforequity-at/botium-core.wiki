This section describes how to configure Botium. There are two configuration concepts:

**Capabilities** are similar to the "DesiredCapabilities" as used in Selenium and Appium: they describe in what context a Chatbot runs (or should run) and how Botium can connect to it. 

**Sources** just describe where Botium can pull the Chatbot container to run. Depending on the operation mode the Chatbot container is required or not.

Botium supports handing over custom **Environment** variables to a Chatbot container (depending on the operation mode, of course).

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

### CONTAINERMODE
_Default: "docker"_

This is one of the most important settings, as it defines the Botium operation mode. The valid values are:
* **docker** for running the Chatbot in a Docker environment
* **fbdirect** for accessing the Chatbot already deployed and running in Facebook
* **watsonconversation** for accessing the [Watson Conversation service](https://www.ibm.com/watson/services/conversation/)

## Capabilities for operation mode "docker"

Those capabilities apply to the "docker" operation mode only.

Botium will construct a docker container for a chatbot automatically (DOCKERIMAGE and STARTCMD capability), based on a [very generic template](https://github.com/codeforequity-at/botium-core/blob/master/src/Dockerfile.botium.template). 

Dockerfile.botium


### STARTCMD
The command line to 


  STARTCMD: 'STARTCMD',
  DOCKERCOMPOSEPATH: 'DOCKERCOMPOSEPATH',
  DOCKERIMAGE: 'DOCKERIMAGE',
  DOCKERUNIQUECONTAINERNAMES: 'DOCKERUNIQUECONTAINERNAMES',
  DOCKERSYSLOGPORT: 'DOCKERSYSLOGPORT',
  DOCKERSYSLOGPORT_RANGE: 'DOCKERSYSLOGPORT_RANGE',

  // Facebook Mocker Settings
  FACEBOOK_API: 'FACEBOOK_API',
  FACEBOOK_WEBHOOK_PORT: 'FACEBOOK_WEBHOOK_PORT',
  FACEBOOK_WEBHOOK_PATH: 'FACEBOOK_WEBHOOK_PATH',
  FACEBOOK_PUBLISHPORT: 'FACEBOOK_PUBLISHPORT',
  FACEBOOK_PUBLISHPORT_RANGE: 'FACEBOOK_PUBLISHPORT_RANGE',
  FACEBOOK_SEND_DELIVERY_CONFIRMATION: 'FACEBOOK_SEND_DELIVERY_CONFIRMATION',
  // Slack Mocker Settings
  SLACK_API: 'SLACK_API',
  SLACK_EVENT_PORT: 'SLACK_EVENT_PORT',
  SLACK_EVENT_PATH: 'SLACK_EVENT_PATH',
  SLACK_OAUTH_PORT: 'SLACK_OAUTH_PORT',
  SLACK_OAUTH_PATH: 'SLACK_OAUTH_PATH',
  SLACK_PUBLISHPORT: 'SLACK_PUBLISHPORT',
  SLACK_PUBLISHPORT_RANGE: 'SLACK_PUBLISHPORT_RANGE',


  // Bot Framework Mocker Settings
  BOTFRAMEWORK_API: 'BOTFRAMEWORK_API',
  BOTFRAMEWORK_APP_ID: 'BOTFRAMEWORK_APP_ID',
  BOTFRAMEWORK_CHANNEL_ID: 'BOTFRAMEWORK_CHANNEL_ID',
  BOTFRAMEWORK_WEBHOOK_PORT: 'BOTFRAMEWORK_WEBHOOK_PORT',
  BOTFRAMEWORK_WEBHOOK_PATH: 'BOTFRAMEWORK_WEBHOOK_PATH',
  BOTFRAMEWORK_PUBLISHPORT: 'BOTFRAMEWORK_PUBLISHPORT',
  BOTFRAMEWORK_PUBLISHPORT_RANGE: 'BOTFRAMEWORK_PUBLISHPORT_RANGE',

## Capabilities for operation mode "fbdirect"

  // Facebook Direct API Settings
  FB_PAGEID: 'FB_PAGEID',
  FB_USER: 'FB_USER',
  FB_PASSWORD: 'FB_PASSWORD',

## Capabilities for operation mode "watsonconversation"


  // Watson Conversation Settings
  WATSONCONVERSATION_URL: 'WATSONCONVERSATION_URL',
  WATSONCONVERSATION_VERSION_DATE: 'WATSONCONVERSATION_VERSION_DATE',
  WATSONCONVERSATION_USER: 'WATSONCONVERSATION_USER',
  WATSONCONVERSATION_PASSWORD: 'WATSONCONVERSATION_PASSWORD',
  WATSONCONVERSATION_WORKSPACE_ID: 'WATSONCONVERSATION_WORKSPACE_ID'



# Source

# Environment

# Debugging and Logging

