The Direct Line API 3.0, part of the Microsoft Bot Framework, enables Botium to talk to a chatbot deployed and running with the Microsoft Bot Framework.

The connector for directline3 is available as Botium plugin ([here](https://github.com/codeforequity-at/botium-connector-directline3) is the repository) and has to be installed as well:

```
> npm install botium-connector-directline3
```

You have to additionally connect the Direct Line channel (with version 3.0) in Azure Portal and obtain the secret (see below) - see [here](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-channel-connect-directline) for instructions.

## Capabilities for operation mode "directline3"

### DIRECTLINE3_SECRET *
The secret for accessing your chatbot from the Azure Portal.

_Note: it is advised to not add this secret to a configuration file but hand it over by environment variable BOTIUM_DIRECTLINE3_SECRET_

### DIRECTLINE3_WEBSOCKET
_true or false_
Wether to use Websocket connection or HTTP polling. Usually, using Websockets is prefered, but sometimes this is not possible (maybe with blocking proxies).

### DIRECTLINE3_POLLINGINTERVAL
_in milliseconds_
HTTP Polling interval

