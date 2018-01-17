# How does Botium connect to a Chatbot ?

Depending on your Chatbot technology, there are several operation modes for Botium.

## Operation Mode "Docker Container"

With the help of docker, Botium launches the Chatbot in a safe Sandbox environment. All services, components, databases the Chatbot requires for operation are launched in the same Sandbox environment as well, connected with a shared private network - the Chatbot itself shouldn't have any notion that it is running in a Sandbox environment.

The connection to the Chatbot APIs are intercepted by Botium though. So, while the Chatbot operates as if it is connected to the Facebook Messenger Platform, to the Microsoft Bot Framework, or to the Slack API, all communication with them is **routed from and to Botium**.

_Usually, no change in Chatbot behaviour or configuration is required, as Botium manipulates the host name resolution within the shared private network._

![](https://github.com/codeforequity-at/testmybot-docs/blob/master/How%20Botium%20Works%20-%20Docker%20Mode.png)

1. Botium is initialized with Capabilities and Source settings.
2. Botium constructs a configuration for a dockerized environment and starts it up with [docker-compose (https://docs.docker.com/compose/) within a private network.
3. **Sending a message to the Chatbot**: Botium connects inside this private network and sends the message to the Chatbot, just as the _real_ Chatbot API would do. The Chatbot won't notice the difference and handle the input.
4. **Receiving a message from the Chatbot**: The Chatbot connects to one of the endpoints Botium placed in the private network, just as the Chatbot would connect to the _real_ Chatbot API. The Chatbot won't notice the difference.
5. Cleanup