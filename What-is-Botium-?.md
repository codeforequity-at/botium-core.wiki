Just as Selenium is about automating web application and Appium is about automating smartphone apps, Botium is about automation of chatbot: a generic API for interacting with chatbot application.


# How does Botium connect to a Chatbot ?

Depending on your Chatbot technology, there are several operation modes for Botium.

## Operation Mode "Docker Container"

With the help of docker, Botium launches the Chatbot in a safe Sandbox environment. All services, components, databases the Chatbot requires for operation are launched in the same Sandbox environment as well, connected with a shared private network - the Chatbot itself shouldn't have any notion that it is running in a Sandbox environment.

The connection to the Chatbot APIs are intercepted by Botium though. So, while the Chatbot operates as if it is connected to the Facebook Messenger Platform, to the Microsoft Bot Framework, or to the Slack API, all communication with them is **routed from and to Botium**.

_Usually, no change in Chatbot behaviour or configuration is required, as Botium manipulates the host name resolution within the shared private network._

![](https://github.com/codeforequity-at/testmybot-docs/blob/master/How%20Botium%20Works%20-%20Docker%20Mode.png)

