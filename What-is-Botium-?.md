Just as Selenium is about automating web application and Appium is about automating smartphone apps, Botium is about automation of chatbot: a generic way for interacting with chatbot application.

# Components

Selenium is the de-facto-standard for testing web applications. Appium is the de-facto-standard for testing smartphone applications. Botium is for testing chatbot applications.

![TestMyBot and Botium](https://github.com/codeforequity-at/botium-docs/blob/master/TestMyBot%20and%20Botium%20Overview.png)

## The Botium-CLI

The [Botium CLI](The-Botium-CLI) provides most of Botium's functionality within a simple command-line program. Installation via "npm" (if Node.js is available) or as all-in-one standalone executable.

```
Botium CLI

Usage: botium-cli.js [options]

Kommandos:
  botium-cli.js run [output]     Run Botium convo files and output test report
                                 with Mocha test runner
  botium-cli.js import [source]  Importing conversations for Botium
  botium-cli.js emulator         Launch Botium console emulator

Optionen:
  --help, -h     Hilfe anzeigen                                        [boolean]
  --version, -V  Version anzeigen                                      [boolean]
  --verbose, -v  Enable verbose output (also read from env variable
                 "BOTIUM_VERBOSE" - "1" means verbose)         [Standard: false]
  --convos, -C   Path to a directory holding your convo files. Can be specified
                 more than once, ending in "--" ("... --convos dir1 dir2 dir3 --
                 ...") (also read from env variables starting with
                 "BOTIUM_CONVOS")                        [array] [Standard: "."]
  --config, -c   Path to the Botium configuration file (also read from env
                 variable "BOTIUM_CONFIG")           [Standard: "./botium.json"]
```

## Botium Scripting

With [Botium Scripting](Botium-Scripting) Botium supports running scripted, pre-defined or pre-recorded conversations without using the API - valueable for users without development skills.

## The Botium Driver API

Botium exports an easy-to-use API for automating starting, interacting and stopping your Chatbot application. Here is a short Botium script:

```
const driver = new BotDriver()
.setCapability(Capabilities.PROJECTNAME, 'Testmybot Sample Calculator')
.setCapability(Capabilities.FACEBOOK_API, true)
.setCapability(Capabilities.FACEBOOK_WEBHOOK_PORT, 3000)  
.setCapability(Capabilities.FACEBOOK_WEBHOOK_PATH, 'facebook/receive')
.setCapability(Capabilities.FACEBOOK_SEND_DELIVERY_CONFIRMATION, false)
.setCapability(Capabilities.CLEANUPTEMPDIR, false)
.setSource(Source.GITURL, 'https://github.com/codeforequity-at/testmybot-sample-calculator.git')  
.setSource(Source.GITPREPARECMD, 'npm install')  .setCapability(Capabilities.STARTCMD, 'node index.js')  
.setEnv('NODE_TLS_REJECT_UNAUTHORIZED', 0)  
.setEnv('NODE_ENV', 'dev')  
.setEnv('page_token', 'sample')  
.setEnv('verify_token', 'sample') 

driver.BuildFluent()  
.Start()  
.UserSaysText('start')  
.WaitBotSaysText((text) => assert('I can do a very advanced scientific calculations for you ("Addition").', text))  
.WaitBotSaysText((text) => assert('Please tell me the first number!', text))  
.UserSaysText('1')  .WaitBotSaysText((text) => assert('Please tell me the second number!', text))  
.UserSaysText('1')  
.WaitBotSaysText((text) => assert('1 + 1 = 2', text))  .WaitBotSaysText((text) => assert('Is this correct ?', text))  
.UserSaysText('yes')  
.WaitBotSaysText((text) => assert('I know.', text))  
.Stop()  
.Clean()  
.Exec()
```

What’s happening there is:

* Botium is told that the chatbot is a Facebook chatbot, developed with the Facebook Messenger Platform SDK
* The code has to be pulled from Github
* Installation commands, startup commands and environment settings are added
* A conversation is started with the chatbot
* Everything is stopped and cleaned afterwards

The API is aligned with Selenium and Appium — there are various capabilities to describe your chatbot application and the runtime environment.

## Page Object Model
Selenium introduced the concept of a [Page Object Model](https://github.com/SeleniumHQ/selenium/wiki/PageObjects) to the test automation world. Botium provides a very simple, but also very generic and standardized Page Object Model tailored to chatbots - just talking to the chatbot and listening to the chatbot:

```
driver.UserSays
driver.WaitBotSays
```

## The Botium Chatbot Sandbox
The chatbot application is placed in a safe sandbox environment with Docker containers. It doesn’t connect to any online services (Facebook Messenger Platform SDK, Microsoft Bot Framework, Slack API, …), but only talks to Botium Driver.

## The Botium Grid and the Botium Agent
Botium Grid allows load distribution to Botium Agents, running on other machines, local or in the cloud. It helps speeding up parallel execution of your Botium scripts.

## Botium Live Connectors
Botium can also connect to already deployed chatbot applications and run your Botium scripts against them.

## Test Authoring Tools

[TestMyBot](https://github.com/codeforequity-at/testmybot) is automated testing for Chatbots. While Botium provides the core technology to host, run and interact with a Chatbot, TestMyBot is a tool suite for Chatbot testers.

![Testmybot Recorder](https://cdn-images-1.medium.com/max/600/1*sTH9HJsT0fehTSwI-veNYw.png)

Test authoring is hard work. TestMyBot includes a tool for recording your chatbot conversations and storing them as test cases.

## Developer Tools
Developer’s life is hard work, too. Chatbot development is made easier with the emulator tools included in TestMyBot. It helps speeding up the trial&error process known as software development.

![Emulator](https://cdn-images-1.medium.com/max/800/0*EcpT4bNQRH-Tnzc_.)

## CT/CI/CD — Continuous Testing / Integration / Delivery
TestMyBot contains helpers for some well-known test runners (Jasmine and Mocha), but can be included in other test runners and pipelines as well.

# Supported Testing Levels - System Testing, Regression Testing, Continous Testing ?

This table gives a rough overview, what testing levels the various Botium containers are compatible with.

| Container Mode | Test Execution Speed | API vs UI/UX | System Testing | Regression Testing | Continuous Testing | Smoke Testing |
| --- | --- | --- | --- | --- | --- | --- |
| docker | medium | API | ✔ | **~** | ✔ | ✖ |
| dialogflow| fast  | API | ✔ | ✔ | ✔ | ✖ |
| fbdirect | slow | UI/UX | **~** | ✔ | ✖ | ✔ |
| inprocess | very fast | API | ✔ | **~** | ✔ | ✖ |
| simplerest | fast | API | ✔ | ✔ | ✔ | ✖ |
| watsonconversation | fast | API | ✔ | ✔ | ✔ | ✖ |
| webspeech | slow  | UI/UX | ✔ | ✔ | ✖ | ✔ |

# Supported Chatbot technologies

Botium does it's best to support all technologies, APIs and SDKs common in a chatbot developer's world. Here is a list of what kind of chatbots Botium can handle:

## Facebook chatbots
* If chatbot source code is available (for example, as Git repository): Botium "docker" mode
* Supported if developed with Microsoft Bot Framework
* Supported if directly connecting to Facebook Messenger Platform (for example, if Botkit is used) 
* Botium "fbdirect" mode supports connecting to a chatbot already running on a Facebook page

## Slack chatbots
* If chatbot source code is available (for example, as Git repository): Botium "docker" mode
* Supported if developed with Microsoft Bot Framework
* Supported if directly connecting to Slack API (for example, if Botkit is used) 

## Microsoft Bot Framework
* If chatbot source code is available (for example, as Git repository): Botium "docker" mode
* If chatbot is already deployed: Directline API 3.0 is supported by Botium
* All channels supported (Facebook, Slack, Skype, ...)

## IBM Watson
* Botium can connect to the Watson conversation service

## Google Dialogflow
* Botium can connect to Google Dialogflow

## Chatbots running on a REST-Interface
* For example, chatbot API endpoint running behind a chat window on a website
* Botium can connect to simple REST based APIs

## Voice Chatbots (Amazon Alexa)
* For example, Amazon Alexa
* Botium uses the [Web Speech API of HTML5](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) to listen and talk to the chatbot
* Botium can use the Skill Management API to connecto to your Alexa Skill

