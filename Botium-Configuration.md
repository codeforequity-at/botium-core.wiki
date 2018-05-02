This section describes how to configure Botium. There are two configuration concepts:

**Capabilities** are similar to the "DesiredCapabilities" as used in Selenium and Appium: they describe in what context a Chatbot runs (or should run) and how Botium can connect to it. 

**Sources** describe where Botium can pull the Chatbot container to run. Depending on the operation mode the Chatbot container is required or not.

Botium supports handing over custom **Environment** variables to a Chatbot container (depending on the operation mode, of course).

# Configuration Source

Botium reads configuration from several configuration sources:

* Settings handed over to the BotDriver via the API have highest priority
* Environment variables "BOTIUM_capability name" / "BOTIUM_source setting name" / "BOTIUM_ENV_<env name>" are read and considered
* In case the environment variable "BOTIUM_CONFIG" points to a file, this file is read, the file format is as described [here](The-Botium-CLI#botium-capabilities-configuration).
* In case a file "botium.json" exists in the current directory, this file is read, the file format is as described [here](The-Botium-CLI#botium-capabilities-configuration).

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

### CONTAINERMODE *
_Default: "docker"_

This is one of the most important settings, as it defines the Botium operation mode. The valid values are:
* **docker** for running the Chatbot in a Docker environment
* **fbdirect** for accessing the Chatbot already deployed and running in Facebook
* **watsonconversation** for accessing the [Watson Conversation service](https://www.ibm.com/watson/services/conversation/)

## Capabilities for operation mode "docker"

Those capabilities apply to the "docker" operation mode only. Botium uses [Docker Compose](https://docs.docker.com/compose/) to construct a sandbox environment for a Chatbot.

Botium will construct a docker container for a chatbot **automatically** (DOCKERIMAGE and STARTCMD capability), based on a [very generic template](https://github.com/codeforequity-at/botium-core/blob/master/src/Dockerfile.botium.template). 
In case the Chatbot doesn't have any special requirements on the docker container, this will work in most projects.

### Customizing the docker container

In case the Chatbot has special requirements, it is possible to add a file **Dockerfile.botium** to the Chatbot source code. If Botium finds this file when constructing the docker container, this file will be used instead.

In case the Chatbot depends on infrastructure components which should be placed in a docker container as well, it is possible to add a file **docker-compose.botium.override.yml** to the Chatbot source code. If Botium finds this file when constructing the docker environment, this file will be added.

_Example: the Chatbot depends on a rethinkdb to work properly. A container for initializing and running rethinkdb will be added to the docker environment._

Finally, in case there are local settings you have to apply to the docker containers, Botium will look for a file named
**docker-compose.botium.override.yml** in the current working directoery and add it to the docker environment as well. 

_Example: On the local machine, all connections have to pass a HTTP proxy. This can be done by adding environment variables to all docker containers._

This behaviour enables Chatbot developers to construct a customized Sandbox environment to run nearly all flavours of Chatbots. As described [in the Botium overview](What-is-Botium-%3F), this docker environment contains mocked endpoints for major Chatbot SDKs for Botium to hook in.

### STARTCMD
The command line to start the Chatbot. This command will be run in the Chatbot directory in the docker container. For Chatbots developed in Node.js, this could be _"npm start"_ for example, or _"NODE_ENV=dev node index.js"_.

### DOCKERCOMPOSEPATH
_Default: "docker-compose"_

The path the the Docker Compose executable.

### DOCKERMACHINEPATH
_Default: "docker-compose"_

The path the the Docker Machine executable (only applicable if DOCKERMACHINE capability is true)

### DOCKERMACHINE
_Default: false_

In case the local infrastructure is based on [Docker Machine and Docker Toolbox](https://docs.docker.com/machine/), this option has to be enabled.

### DOCKERIMAGE
_Default: "node:boron"_

The docker image to use for the Chatbot. As Botium itself is developed in Node.js, the default docker image is for Node.js as well.

### DOCKERUNIQUECONTAINERNAMES
_Default: "false"_

Botium names the constructed docker container according to the project name. When running multiple Botium instances in parallel, it can be useful to set this capability to "true" so the container names for parallel sessions won't interfere.

### DOCKERSYSLOGPORT and DOCKERSYSLOGPORT_RANGE
_Default: DOCKERSYSLOGPORT_RANGE "47100-47299"_

Botium collects the console output from the Chatbot docker container with an [integrated syslog server](https://docs.docker.com/engine/admin/logging/syslog/). When running multiple Botium instances in parallel, it can be useful to select different tcp port ranges for each session. When using the "DOCKERSYSLOGPORT_RANGE" option, Botium will select the first free tcp port in this range.

***
_The following settings are required for Facebook Chatbots only_

### FACEBOOK_API
When this capability is "true", Botium will add the mocked Facebook SDK endpoint to the docker environment.

### FACEBOOK_WEBHOOK_PORT and FACEBOOK_WEBHOOK_PATH *
Botium needs to know the TCP port and the [Facebook Webhook url path](https://developers.facebook.com/docs/messenger-platform/webhook) of the Chatbot. The hostname will be derived from the docker environment.
For a Chatbot developed with [Botkit](https://github.com/howdyai/botkit), typical settings are:
* FACEBOOK_WEBHOOK_PORT: 3000
* FACEBOOK_WEBHOOK_PATH: "facebook/receive"

### FACEBOOK_PUBLISHPORT and FACEBOOK_PUBLISHPORT_RANGE
_Default: FACEBOOK_PUBLISHPORT_RANGE "46300-46499"_

Botium connects to the mocked endpoint on one of these ports. It could be required to change this if you are running parallel session of Botium.

### FACEBOOK_SEND_DELIVERY_CONFIRMATION
_Default: "true"_

In case the Facebook Chatbot requires a [delivery confirmation](https://developers.facebook.com/docs/messenger-platform/reference/webhook-events/message-deliveries) to work properly, set this capability to "true".

***
_The following settings are required for Slack Chatbots only_

### SLACK_API
When this capability is "true", Botium will add the mocked Slack SDK endpoint to the docker environment.

### SLACK_EVENT_PORT and SLACK_EVENT_PATH *
Botium needs to know the TCP port and the [Slack Events url path](https://api.slack.com/events-api) of the Chatbot. The hostname will be derived from the docker environment.
For a Chatbot developed with [Botkit](https://github.com/howdyai/botkit), typical settings are:
* SLACK_EVENT_PORT: 3000
* SLACK_EVENT_PATH: "slack/receive"

### SLACK_OAUTH_PORT and SLACK_OAUTH_PATH *
Botium needs to know the TCP port and the [Slack Oauth url path](https://api.slack.com/events-api) of the Chatbot. The hostname will be derived from the docker environment.
For a Chatbot developed with [Botkit](https://github.com/howdyai/botkit), typical settings are:
* SLACK_OAUTH_PORT: 3000
* SLACK_OAUTH_PATH: "oauth"

### SLACK_PUBLISHPORT and SLACK_PUBLISHPORT_RANGE
_Default: SLACK_PUBLISHPORT_RANGE "46100-46299"_

Botium connects to the mocked endpoint on one of these ports. It could be required to change this if you are running parallel session of Botium.

***
_The following settings are required for Bot Framework Chatbots only_

### BOTFRAMEWORK_API
When this capability is "true", Botium will add the mocked Bot Framework endpoint to the docker environment.

### BOTFRAMEWORK_APP_ID *
### BOTFRAMEWORK_CHANNEL_ID
_Default: "facebook"_

### BOTFRAMEWORK_WEBHOOK_PORT and BOTFRAMEWORK_WEBHOOK_PATH *
_Default: BOTFRAMEWORK_WEBHOOK_PATH "api/messages"_
_Default: BOTFRAMEWORK_WEBHOOK_PORT "3978"_

### BOTFRAMEWORK_PUBLISHPORT and BOTFRAMEWORK_PUBLISHPORT_RANGE
_Default: BOTFRAMEWORK_PUBLISHPORT_RANGE "46500-46699"_

Botium connects to the mocked endpoint on one of these ports. It could be required to change this if you are running parallel session of Botium.

## Capabilities for operation mode "fbdirect"

### FB_PAGEID *

### FB_USER *

### FB_PASSWORD *

## Capabilities for operation mode "watsonconversation"

### WATSONCONVERSATION_URL
_Default: "https://gateway.watsonplatform.net/conversation/api"_

### WATSONCONVERSATION_VERSION_DATE
_Default: "2017-05-26"_

### WATSONCONVERSATION_USER * and WATSONCONVERSATION_PASSWORD *
Service credentials for your IBM Watson instance - see [here](https://console.bluemix.net/docs/services/watson/getting-started-credentials.html#service-credentials-for-watson-services) how to create them for your IBM Watson account.

### WATSONCONVERSATION_WORKSPACE_ID *
The Workspace ID to use. You can find it in the IBM Watson Assistant Dashboard when clicking on "View Details" in the popup menu of a workspace.

### WATSONCONVERSATION_USE_INTENT
_Default: false_
If this capability is enabled, Botium will use the resolved intent as text output instead of the actual text output from IBM Watson.

### WATSONCONVERSATION_COPY_WORKSPACE
_Default: false_

This capability will copy the Watson workspace and run the Botium script on the new workspace (and delete it afterwards). Typically, when running a large amount of tests on production conversation service, the Watson workspace should not get "polluted" with test data - enabling this capability will prevent that. 
_Attention: as the copied workspace will run through Watson training session, it could take some time until the copied workspace is available. Botium will only continue after training is complete_

## Capabilities for operation mode "simplerest"
Lots of chatbots connect to a simple HTTP/JSON based API in the backend to handle user requests and prepare the responses. This container mode enabled Botium to connect to such an API.
* HTTP POST and HTTP GET is supported
* Session tracking is supported ("Context"). The context can be initialized and will be updated after each request/response and can be used for example to track a session-id (often called "conversation id") or additional conversation state information.
* Using [Mustache templates](https://mustache.github.io/) to dynamically construct HTTP Headers, Body and URL from context ("context" scope in the mustache template) and message content ("msg" scope)

### SIMPLEREST_URL *
This points to the URL of your endpoint. On each request, the URL can be adapted to current context and message by using Mustache rendering.

**Example: Constructing the URL from context and message content**

_https://my-api-website/api/{{context.conversation_id}}/{{msg.messageText}}_

The URL is constructed by a base URL (https://my-api-website/api/) and extended by a context variable ("conversation_id") which has been retrieved previously and by the text of the current message to send to the chatbot.

### SIMPLEREST_METHOD
_Default: GET_

Either GET or POST

### SIMPLEREST_HEADERS_TEMPLATE
If you require HTTP headers to be sent to the endpoint (for example for authorization), this is the capability to configure. The headers are constructed as Mustache template and can be extended with current context or message variables.

It is a JSON structure which contains key/value pairs for HTTP headers and values.

**Example: Sending an API Token**

_{ "apiToken": "testapitoken" }_

### SIMPLEREST_BODY_TEMPLATE
For POST endpoints, the HTTP body to be sent to the endpoint. Again, Mustache rendering is applied.

**Example: Sending the message text and the current conversation id in the HTTP body**

_{ "text": "{{msg.messageText}}", "conversation_id": "{{context.conversation_id}}" }_

### SIMPLEREST_BODY_RAW
By default, a JSON structure is sent to the HTTP endpoint. If you want to send raw data (for example: x-www-form-urlencoded), set this capability to prevent JSON formating.

### SIMPLEREST_RESPONSE_JSONPATH(*)
This capability is for extracting the actual response texts from the HTTP response body of the endpoint. This is given as a [JSONPath Expression](http://goessner.net/articles/JsonPath/), and in case your endpoint returns more than one response, there can be given additional capabilities starting with the SIMPLEREST_RESPONSE_JSONPATH-prefix. Every single capability is evaluated against the HTTP response body of the endpoint, yielding one chatbot response message per expression.

**Example: the "text" attribute of the JSON response contains the message content**

_setCapability(Capabilities.SIMPLEREST_RESPONSE_JSONPATH, '$.text.*')_

**Example: there are additional "quick response" elements to be extracted**

_setCapability(Capabilities.SIMPLEREST_RESPONSE_JSONPATH + '_qr', '$.quick_response.*')_

### SIMPLEREST_CONTEXT_JSONPATH
The session variables you have to store in the current session context are extracted from the HTTP response body of the endpoint. This is a [JSONPath Expression](http://goessner.net/articles/JsonPath/), just use "$" to use the full HTTP response body as session context.

### SIMPLEREST_INIT_TEXT
Some chatbots require an introductory "trigger" text from the user to start working (and maybe present a welcome message). To get the conversation rolling, the text in this capability is sent to the endpoint before actually starting the conversation. The context is evaluated (see SIMPLEREST_CONTEXT_JSONPATH), but the text response is ignored. 

### SIMPLEREST_INIT_CONTEXT
The initial value for the session context.

**Example: init context variable "conversation_id"**

_{ "conversation_id": "none" }_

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