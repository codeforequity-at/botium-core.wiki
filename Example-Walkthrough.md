A little code is better than a thousand words ... to get a first look at what Botium feels like, this section presents a walkthrough for some of the [samples](https://github.com/codeforequity-at/botium-core/tree/master/samples).

# Preparation

These steps are generic and any troubles here are not related to Botium. Please use your favourite search engine for help.

## Install requirements
* Install [Node.js](https://nodejs.org/en/download/current/)
* Install [docker](https://docs.docker.com/install/)
* Install [docker-compose](https://docs.docker.com/compose/install/)

## Initialize Botium directory

Open a command line window, create a directory, initialize NPM and download Botium package.

```
mkdir botium
cd botium
npm init
npm install --save botium-core
```

# Sample 1: Microsoft Bot Framework - Survey

* Automating a [Sample chatbot](https://github.com/Microsoft/BotBuilder-Samples/tree/master/Node/core-CreateNewConversation) provided by Microsoft Bot Framework
* Using [Botium container mode](https://github.com/codeforequity-at/botium-core/wiki/Botium-Configuration#capabilities-for-operation-mode-docker) ["docker"](https://github.com/codeforequity-at/botium-core/wiki/How-does-Botium-work-%3F#operation-mode-docker-container)
* Botium sample code [available here](https://github.com/codeforequity-at/botium-core/blob/master/samples/botframework/botiumFluent.js)

Create a Javascript file (*.js) or copy the full sample code from above. The following steps comment on the full sample code.

## Load botium library
First, load the botium library and required classes.

```
const BotDriver = require('botium-core').BotDriver
const Capabilities = require('botium-core').Capabilities
const Source = require('botium-core').Source

```
## Configure capabilities
Tell Botium what kind of chatbot is under test and how to connect to it. In this sample, the chatbot should be loaded into a docker container and Botium has to hook into the Microsoft Bot Framework.

```
const driver = new BotDriver()
  .setCapability(Capabilities.PROJECTNAME, 'core-CreateNewConversation')
  .setCapability(Capabilities.CONTAINERMODE , 'docker')
  .setCapability(Capabilities.BOTFRAMEWORK_API, true)
  .setCapability(Capabilities.BOTFRAMEWORK_APP_ID, 'my microsoft app id')
  .setCapability(Capabilities.BOTFRAMEWORK_CHANNEL_ID, 'facebook')
```

## Configure chatbot repository
Botium retrieves the chatbot code directly from the source Github repository. As an alternative, the repository could be cloned first and loaded from a local directory. In a CI environment, loading from Git usually makes more sense.
Additionally, the command to initialize the Git repository ("npm install"), the command to start the chatbot service ("npm start") and some environment variables are required to run the sample chatbot.

```
driver.setSource(Source.GITURL, 'https://github.com/Microsoft/BotBuilder-Samples.git')
  .setSource(Source.GITDIR, 'Node/core-CreateNewConversation')
  .setSource(Source.GITPREPARECMD, 'npm install')
  .setCapability(Capabilities.STARTCMD, 'npm start')
  .setEnv('MICROSOFT_APP_ID', 'my microsoft app id')
  .setEnv('MICROSOFT_APP_PASSWORD', 'my microsoft app password')
  .setEnv('NODE_DEBUG', 'botbuilder')
  .setEnv('DEBUG', '*')
```

## Running a conversation and evaluate response
Botium provides a "[fluent interface](https://en.wikipedia.org/wiki/Fluent_interface)".

First, the Botium driver is initialized (work directory created, repository downloaded, docker network constructed, ...) and started.

```
driver.BuildFluent()
  .Start()
  ...
```

Then, a conversation is started by sending input to the chatbot ("UserSaysText") or by waiting for a reaction from the chatbot ("WaitBotSaysText"). The conversation is tailored to the chatbot in use. In case chatbot doesn't react or shows unexpected reaction, the conversation is ended immediately.

```
  ...
  .UserSaysText('hi bot')
  .WaitBotSaysText((text) => assert('You\'ve been invited to a survey! It will start in a few seconds...', text))
  .WaitBotSaysText(null, 10000, (text) => assert('Hello... What\'s your name?', text))
  .UserSaysText('John')
  .WaitBotSaysText((text) => assert('Hi John, How many years have you been coding?', text))
  .UserSaysText('5')
  .WaitBotSaysText((text) => assert('What language do you code Node using?', text))
  .UserSaysText('CoffeeScript')
  .WaitBotSaysText((text) => assert('Got it... John you\'ve been programming for 5 years and use CoffeeScript.', text))
  ...
```

In the end, Botium is stopped and some cleanup tasks are performed.
**Don't forget the "Exec" call, otherwise nothing will be executed at all!**

```
  ...
  .Stop()
  .Clean()
  .Exec()
  ...
```

## Run the program and watch output
Now run the program as usual in a command line window.

```
[ec2-user@ip-172-30-0-104 botframework]$ node botiumFluent.js
SUCCESS: Got Expected <You've been invited to a survey! It will start in a few seconds...>
SUCCESS: Got Expected <Hello... What's your name?>
SUCCESS: Got Expected <Hi John, How many years have you been coding?>
SUCCESS: Got Expected <What language do you code Node using?>
SUCCESS: Got Expected <Got it... John you've been programming for 5 years and use CoffeeScript.>
READY
[ec2-user@ip-172-30-0-104 botframework]$

```

_Note: to get more insights what happens under the hood, please [enable logging](Troubleshooting#enable-logging)_

# Sample 2: Google Home Assistant - Book a room

tbd


