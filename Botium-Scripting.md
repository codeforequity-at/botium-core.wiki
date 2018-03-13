Apart from accessing Botium functionality with the Botium API, Botium supports running scripted, pre-defined or pre-recorded conversations. A conversation consists of a collection of

* *User inputs* which are sent to the chatbot ("UserSays")
* *Bot responses* which are expected to be received from the chatbot ("WaitBotSays")

In case there are any differences in the bot responses from the pre-recorded scripts, the script returns a failure notification to the caller.

Suppose the scripted conversations are all placed into a "convos" subdirectory, running all of them at once is just a matter of some lines of code:

```
driver.BuildFluent()
  .ReadScripts('convos')
  .RunScripts()
  .Exec()
```


# Convos and Utterances

# Composing in Text files

It should be so simple that everyone could compose the conversation files manually. Here is an example for a simple test conversation:

    Call Me Captain
    A simple Test Case 

    #me
    hello

    #bot
    Try: `what is my name` or `structured` or `call me captain`

    #me
    call me captain

    #bot
    Got it. I will call you captain from now on.

    #me
    who am i

    #bot
    Your name is captain

## Conversation Syntax

The rules are simple:
* The first line is the name of the conversation or test case
* The second line up to the first line starting with # is an optional description text
* A line starting with #me will send the following text to your Chatbot
  * Anything following will be the channel to send to - for example: #me #private will send the message to the private channel (Slack only)
* A line starting with #bot will expect your Chatbot to answer accordingly
  * Anything following will be the channel to listen to - for example: #bot #general will wait for a message on the #general-channel (Slack only)
  
That's it. 

## Structured Messages
For sending or receiving structured messages, you can include the message content in this conversation files as well:

    #bot
    {
        "message": {
            "attachment": {
                "type": "template",
                "payload": {
                    ....
                }
            }
        }
    }

    #me
    {
        "postback": {
            "payload": "White T-Shirt"
        }
    }

## Utterances syntax

* First line contains a "reference code" for the utterances
* Following lines contain sample utterances

Example file:

    HELLO
    hi
    hello
    nice day


# Composing in Excel files