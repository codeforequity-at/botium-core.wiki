Just as Selenium is about automating web application and Appium is about automating smartphone apps, Botium is about automation of chatbot: a generic API for interacting with chatbot application.

# Components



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
* All channels supported (Facebook, Slack, Skype, ...)

## IBM Watson
* Botium can connect to the Watson conversation service

## Chatbots running on a REST-Interface
* For example, chatbot API endpoint running behind a chat window on a website
* Botium can connect to simple REST based APIs

# Relationship to TestMyBot

[TestMyBot](https://github.com/codeforequity-at/testmybot) is automated testing for Chatbots. While Botium provides the core technology to host, run and interact with a Chatbot, TestMyBot is a tool suite for Chatbot testers.

![TestMyBot and Botium](https://github.com/codeforequity-at/testmybot-docs/blob/master/TestMyBot%20and%20Botium%20Overview.png)



