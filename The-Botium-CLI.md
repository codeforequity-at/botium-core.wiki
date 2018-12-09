The Botium CLI is a standalone program providing Botium core functions from the command line. It can be used interactivly on the command prompt or included in a build pipeline. It is available als Node.js module (if Node.js installation available) and as simple one-file, no-install executable for download.

Use it for:
* Interactively communicate with your chatbot through an emulator (console- or browser-based)
* Automatically run all your scripted conversations against your chatbot and output a test report
* Import conversation scripts or utterances from some source (for example, from IBM Watson workspace)
* more to come ...

# Installation

### Download latest executable, standalone program from [here](http://botium-artifacts.s3-website-eu-west-1.amazonaws.com/) ###

In case you have Node.js installed on your system, just install the botium-cli module globally:
```
> npm install -g botium-cli
```

# Usage Examples

[10 Minutes: Codeless Test Automation for IBM Watson Chatbots](https://chatbotsmagazine.com/10-minutes-codeless-test-automation-for-ibm-watson-chatbots-d71eac9626d7)

# Getting help

The program shows instructions on the commandline. To get help, just enter the command followed by "help":

```
> botium-cli help
> botium-cli run help
> botium-cli import help
...
```
# Botium Capabilities configuration

The chatbot capabilities are described in a configuration file. By default, the file named "botium.json" in the current directory is used, but it can be specified with the "--config" command line parameter.
The configuration file holds capabilities, envs and sources. Configuration via environment variables is supported as well.


```
{
  "botium": {
    "Capabilities": {
      "PROJECTNAME": "botium-sample1",
      ....
    },
    "Sources: {
      ....
    },
    "Envs": {
      "NODE_TLS_REJECT_UNAUTHORIZED": 0,
      ....
    }
  }
}
```

# Commands

## botium-cli init

Prepare a directory for Botium usage:
* Adds a simple botium.json
* Adds a sample convo file

## botium-cli run

Automatically run all your scripted conversations against your chatbot and output a test report

## botium-cli import

Import conversation scripts or utterances from some source (for example, from IBM Watson workspace)

## botium-cli emulator

Especially with structured messages, it can become uncomfortable to write conversation files manually. Botium contains two emulators to support you with browsing and writing your conversation files:

### Browser Emulator
The Botium Browser Emulator provides a simple browser interface to record and organize your test cases, and to interact with your Chatbot.

![Botium Browser Emulator](https://github.com/codeforequity-at/botium-docs/blob/master/deprecated/screenshots/ide_demo.png)

Running it is simple:

    $ botium-cli emulator browser

To specify directory holding your convo files and to specify the configuration file:

    $ botium-cli emulator browser --convos=./spec/convo --config=./spec/botium.json

### Console Emulator
The Botium Console Emulator is a basic command line interface to your chatbot running within Botium . You can record and save your conversation files.

![Botium Console Emulator](https://github.com/codeforequity-at/botium-docs/blob/master/deprecated/screenshots/chat.png)

Running it is simple:

    $ botium-cli emulator console









