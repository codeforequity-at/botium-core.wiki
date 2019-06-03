## Capabilities for operation mode "simplerest"
Lots of chatbots connect to a simple HTTP/JSON based API in the backend to handle user requests and prepare the responses. This container mode enabled Botium to connect to such an API.
* HTTP POST and HTTP GET is supported
* Session tracking is supported ("Context"). The context can be initialized and will be updated after each request/response and can be used for example to track a session-id (often called "conversation id") or additional conversation state information.
* Using [Mustache templates](https://mustache.github.io/) to dynamically construct HTTP Headers, Body, URL, ConversationId, and StepId. 
* You can use in Mustache the context ("context" scope in the mustache template) and message content ("msg" scope). You can reach scripting memory variables too ("msg.scripting") and [all the functions as in scripting memory](https://botium.atlassian.net/wiki/spaces/BOTIUM/pages/491664/Botium+Scripting+-+BotiumScript#Scripting-memory-functions).
* The mustache templates are fed with a unique "conversationId" (by conversation) and a unique "stepId" (for each sent message) in the "botium" scope

_Important: In case you don't want Mustache to do URL/HTML encoding with your texts (which you typically don't want for HTTP POST endpoints), use triple braces {{{ ... }}} as placeholders instead of two_

### Some Mustache examples:
* Using `length` scripting memory variable: `{{msg.scriptingMemory.length}}` 
* Using `year` function: `{{fnc.year}}`
* Using `random` function with parameter: `{{#fnc.random}}5{{/fnc.random}}`
* Using `random` function with parameter from scripting memory: `{{#fnc.random}}{{msg.scriptingMemory.length}}{{/fnc.random}}`
* Executing code: {{#fnc.func}} 1 + 2 {{/fnc.func}}`
* Executing code from scripting memory: {{#fnc.func}}{{msg.scriptingMemory.javaScript}}{{/fnc.func}}`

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

### SIMPLEREST_REQUEST_HOOK:
This is a dynamic way to change the request options right before it is sent out. You can use the same variables (__context__,  __msg__, __botium__) as in Mustache. You can even change them, but usually you wont.

The format of the request options is described in [request npm package]( https://www.npmjs.com/package/request#requestoptions-callback)

You can use this capability many ways:
* Function:
```
  SIMPLEREST_REQUEST_HOOK: ({ requestOptions, context }) => {
    requestOptions.body = { bodyField: 'val', bodyField2: context.contextField }
    context.contextField = 'new value'
  }
```
You can use __msg__ and __botium__ same way as __context__. 
* JavaScript as string:
```
  SIMPLEREST_REQUEST_HOOK: `
    requestOptions.body = {bodyField: 'val', bodyField2: context.contextField}
    context.contextField = 'new value'
  `
```
* Java script module:
```
  SIMPLEREST_REQUEST_HOOK: `<module name>`
```
the module must be a single function.:
```
module.exports = ({ requestOptions, context }) => {
   requestOptions.body = { bodyField: 'val', bodyField2: context.contextField }
   context.contextField = 'new value'
}
```

### SIMPLEREST_RESPONSE_JSONPATH(*)
This capability is for extracting the actual response texts from the HTTP response body of the endpoint. This is given as a [JSONPath Expression](http://goessner.net/articles/JsonPath/) ([JSONPath online evaluator](https://jsonpath.com/)) and in case your endpoint returns more than one response, there can be given additional capabilities starting with the SIMPLEREST_RESPONSE_JSONPATH-prefix. Every single capability is evaluated against the HTTP response body of the endpoint, yielding one chatbot response message per expression.

**Example: the "text" attribute of the JSON response contains the message content**

_setCapability(Capabilities.SIMPLEREST_RESPONSE_JSONPATH, '$.text.*')_

**Example: there are additional "quick response" elements to be extracted**

_setCapability(Capabilities.SIMPLEREST_RESPONSE_JSONPATH + '_qr', '$.quick_response.*')_

### SIMPLEREST_CONTEXT_JSONPATH
The session variables you have to store in the current session context are extracted from the HTTP response body of the endpoint. This is a [JSONPath Expression](http://goessner.net/articles/JsonPath/), just use "$" to use the full HTTP response body as session context.

### SIMPLEREST_MEDIA_JSONPATH
JSONPath Expression for retrieving media attachments from response body.

### SIMPLEREST_BUTTONS_JSONPATH
JSONPath Expression for retrieving buttons from response body.

### SIMPLEREST_RESPONSE_HOOK:
Botium extracts text, buttons, and media from response.:
```
{
  messageText: 'Choose please!',
  buttons: [
    'button1',
    'button2'
  ],
  media: [
    'http://somesite.com/choose.jpg'
  ]
}
```
Before Botium processes this message, you are able to alter it. 


The format of the request options is described in [request npm package]( https://www.npmjs.com/package/request#requestoptions-callback)

You can use this capability many ways:
* Function:
```
  SIMPLEREST_REQUEST_HOOK: ({ requestOptions, context }) => {
    requestOptions.body = { bodyField: 'val' }
    context.contextField = 'val'
  }
```
You can use __msg__ and __botium__ same way as __context__. 
* JavaScript as string:
```
  SIMPLEREST_REQUEST_HOOK: `
    requestOptions.body = {bodyField: 'val'}
    context.contextField = 'val'
  `
```
* Java script module:
```
  SIMPLEREST_REQUEST_HOOK: `<module name>`
```
the module must be a single function.:
```
module.exports = ({ requestOptions, context }) => {
   requestOptions.body = { bodyField: 'val' }
   context.contextField = 'val'
}
```

### SIMPLEREST_INIT_TEXT
Some chatbots require an introductory "trigger" text from the user to start working (and maybe present a welcome message). To get the conversation rolling, the text in this capability is sent to the endpoint before actually starting the conversation. The context is evaluated (see SIMPLEREST_CONTEXT_JSONPATH), but the text response is ignored. 

### SIMPLEREST_INIT_CONTEXT
The initial value for the session context.

**Example: init context variable "conversation_id"**

_{ "conversation_id": "none" }_

### SIMPLEREST_PING_URL
Botium will only start as soon as this URL is available (returns a non-error response) - for example, to wait until the bot service in the background is up and running.

### SIMPLEREST_PING_URL
Botium will only start as soon as this URL is available (returns a non-error response) - for example, to wait until the bot service in the background is up and running.

### SIMPLEREST_CONVERSATION_ID_TEMPLATE
Optional Mustache template. If it is not set, then an uuid will be generated. 

**Example: generating 13 digit long timestamp**

_{{fnc.timestamp}}_

### SIMPLEREST_STEP_ID_TEMPLATE
Optional Mustache template. If it is not set, then an uuid will be generated. 

**Example: generating 8 digit long random number**

_{{#fnc.random}}8{{/fnc.random}}_
