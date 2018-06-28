The Botium Grid allows you to distribute Botium tests over several machines. Just start the Botium Agent on a remote machine and connect your Botium scripts to the remote agent.

# Starting the Botium Agent

## ... with Botium CLI

Install the [Botium CLI](The-Botium-CLI) and run this command for showing the command line options:

`> botium-cli agent help`

And this one to start the Botium Agent:

`> botium-cli agent`

## ... from botium-core source code

Clone the [Github repository](https://github.com/codeforequity-at/botium-core) and run:

```
> npm install
> npm run agent
```

# Using the Botium Agent

## ... from a Botium script

Set these capabilities:
* _BOTIUMGRIDURL_ to http://remoteservername:46100 (default Botium Agent port)
* _BOTIUMAPITOKEN_ for setting the Botium API Token

And run your script as usual.

## ... from another client

Botium Agent exports a very simple HTTP/JSON API (see [Swagger definition](https://github.com/codeforequity-at/botium-core/blob/master/src/grid/agent/swagger.json)). This can be used from any programming language capable of doing HTTP communication, or from tools like [Tricentis Tosca](https://www.tricentis.com/de/tricentis-tosca-testsuite/
) and [Postman](https://www.getpostman.com/)/[Newman](https://github.com/postmanlabs/newman).

# Security

Botium Agent should be started with security enabled. The environment variable "BOTIUM_API_TOKEN" is expected to contain the API Token ("password") the clients should send in all HTTP requests (in HTTP-Header "BOTIUM_API_TOKEN").








