Apart from accessing Botium functionality with the Botium API, Botium supports running scripted, pre-defined or pre-recorded conversations, __BotiumScript__. A conversation consists of a collection of

* *User inputs* which are sent to the chatbot ("UserSays")
* *Bot responses* which are expected to be received from the chatbot ("WaitBotSays")
* *Asserters and Logic Hooks* to add advanced assertion or conversation flow logic

In case there are any differences in the bot responses from the pre-recorded scripts, the script returns a failure notification to the caller.

Suppose the scripted conversations are all placed into a "convos" subdirectory, running all of them at once is just a matter of some lines of code:

```
driver.BuildFluent()
  .ReadScripts('convos')
  .Start()
  .RunScripts()
  .Exec()
```


# Convos, Utterances, Scripting Memory

Botium separates conversation structure from conversation content - you can read about this concept [here](https://chatbotsmagazine.com/how-to-test-a-chatbot-part-3-the-quest-for-test-cases-cb7a90238a40).

And you can reuse the same convo more times with Scripting Memory as described [here](https://github.com/codeforequity-at/botium-core/wiki/Botium-Scripting#scripting-memory).


When feeding Botium with **text files**, 
 * a file named "*.convo.txt" will be considered as conversation file, 
 * a file named "*.pconvo.txt" will be considered as partial conversation file, 
 * a file named "*.utterances.txt" will be considered to contain utterances.
 * while a file named "*.scriptingmemory.txt" will be considered to contain scripting memory data.

When feeding Botium with **Excel files**, the worksheet names point to either conversations, partial conversations utterances, or scripting memory entries.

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
* A line starting with #me will send the text following on the next line(s) to your chatbot
  * Anything following the #me in the same line will be the channel to send to - for example: #me #private will send the message to the private channel (Slack only)
  * In case there is a registered utterance detected with matching reference code (see below), the utterance samples are expanded (one conversation for each utterance) and sent to the chatbot (depending on [Botium settings](Botium-Configuration#capabilities)) 
  * If the message to send is not specified, then an empty message will be sent to bot
* A line starting with #bot will expect your chatbot to answer accordingly
  * Anything following the #bot in the same line will be the channel to listen to - for example: #bot #general will wait for a message on the #general-channel (Slack only)
  * In case there is a registered utterance detected with mathing reference code (see below), your chatbot is expected to answer with one of the sample utterances
  * In case the utterance starts with a "!", the answer is checked to NOT match the text or one of the utterances samples
  * If the message to receive is not specified, then the answer wont be checked.
* A line starting with #begin will be used on conversation begin only (mainly for asserters and logic hooks, see next section)
* A line starting with #end will be used on conversation end only (mainly for asserters and logic hooks, see next section)

That's it. 

### Special considerations

* Depending on [Botium settings](Botium-Configuration#capabilities) the bot's answers are either checked as regular expression or as simple substring matching (case sensitive or case insensitive).
* Depending on [Botium settings](Botium-Configuration#capabilities) the text sent to the bot can be "expanded" to send every single sample utterance or just one of them (selected by random).
* Utterances samples can be parameterized by rules of [util.format](https://millermedeiros.github.io/mdoc/examples/node_api/doc/util.html)
  * Example: if #me shows the text "SHOW_BALANCE 123123", and there is an utterance "SHOW_BALANCE" with one of the samples "show me the balance for my account %s", the "%s" will be replaced with "123123".

## Asserters and Logic Hooks

Asserters and Logic Hooks are used to inject advanced assertion or conversation logic into the conversation flow. They can be added at any position inside the convo file.

    Call Me Captain
    A simple Test Case 

    #me
    PAUSE 5000
    hello

_PAUSE_ is one of the integrated logic hooks, which will just wait for a defined amount of time. The text following the asserter/logic hook reference name are the arguments, separated by a pipe sign ("|").

Some asserters and logic hooks are integrated into Botium, others are available as additional NPM packages, and you can develop them on your own.

__Integrated Logic Hooks:__
* __PAUSE__ (argument: pause time in milliseconds), used in a #me section, will pause before text is sent to bot
* __WAITFORBOT__ (argument: wait timeout in milliseconds), used in a #bot section, will wait for a bot response for given amount of milliseconds (or forever if nothing is given)
* __INCLUDE__ (argument: name of a partial conversation), will insert the referenced partial conversation in the current conversation
* __SET_SCRIPTING_MEMORY__ (arguments: name of the variable, new value) Sets/overwrites a variable.
  * Can be used in #begin, #me, and #bot sections, and in botium,json as global.
  * You should start the variable name usually without "$" (Use "$" if you want to use logic hook argument replacement) 
  * It is executed in the end of the section. 

So this wont work as expected:

    #me
    SET_SCRIPTING_MEMORY orderNum|111
    pls tell me the status for $orderNum

But you can do it this way:

    #begin
    SET_SCRIPTING_MEMORY orderNum|111

    #me
    pls tell me the status for $orderNum

* __CLEAR_SCRIPTING_MEMORY__ (arguments: name of the variable) Deletes a variable.
  * Can be used in #begin, #me, and #bot sections, but not in botium,json as global. (Global clear has no sense. There is nothing to clear there)
  * You should start the variable name usually without "$" (Use "$" if you want to use logic hook argument replacement) 
  * It is executed in the end of the section as __SET_SCRIPTING_MEMORY__.

__Integrated Asserters:__
* __BUTTONS__ (arguments: button texts to look out for), used in #bot section, will assert that buttons with text are present in response
* __MEDIA__ (arguments: media uri to look out for), used in #bot section, will assert that media files are attached in the response 
* __INTENT__ (arguments: intent name to look out for), used in #bot section, will assert that bot answered with the specified intent. Not compatible with all connectors.
* __INTENT_CONFIDENCE__ (arguments: minimal accepted confidence, like "70" for 70%), used in #bot section, will assert that bot answered with at least the specified minimal confidence. Not compatible with all connectors.
* __ENTITIES__ (arguments: expected entities like "from|to", or minimal entities like "from|..." ), used in #bot section, will assert that bot answered with the specified entities.

__Other Asserters and Logic Hooks:__
There are others available as NPM package you have to install first. For example, [this one](https://github.com/codeforequity-at/botium-asserter-basiclink) asserts the presence of hyperlinks in the response text.

__Develop Custom Asserters:__
Yes, this is possible, development skills required. [Sample Code](https://github.com/codeforequity-at/botium-core/tree/master/samples/extensions/logichooks) available.

## User Input Methods

Main communication channel between a user and chatbot is text. Some chatbots provide simple user interface elements such as buttons:

    Click a button

    #me
    show me some buttons
    
    #bot
    BUTTONS Button1|Button2|Button3
    
    #me
    BUTTON Button1

_BUTTON_ will make Botium simulate a click on a button. The implementation depends on the connector in use - for example, the [Webdriver connector](https://github.com/codeforequity-at/botium-connector-webdriverio) will look for a HTML button and simulate a user click.

__Integrated User Inputs:__
* __BUTTON__ (argument: button text), will simulate a button click
* __MEDIA__ (global argument baseUri: base media location, argument: url to a media file), will simulate user sending a picture (url resolved relative to the baseUri or to the convo file)

__Develop Custom User Input methods:__
Yes, this is possible, development skills required.

## Utterances syntax

* First line contains a "reference code" for the utterances
* Following lines contain sample utterances

Example file:

    HELLO
    hi
    hello
    nice day

An example for a convo - saying "hello" to the bot should make the bot anwer "hi" or "hello" or any other of the above utterance samples.

    Reply to hello

    #me
    Hello, Bot!

    #bot
    HELLO

# Composing in Excel files

You can use all features of Botium in Excel files as well. Wether to use Excel or Text is up to you.

Excel files for Botium have a very simple structure. For convos:
* Left column corresponds to the _#me_ tag
* Right column corresponds to the _#bot_ tag
* An empty row means the convo is over, and the next will start below

For utterances:
* Left column has the utterance name
* Right column holds the list of utterance texts

_You can download an Excel file to use as a template [here](https://github.com/codeforequity-at/botium-core/blob/master/samples/scripting/convofiles/helloworld.xlsx)._

You have to tell Botium the sheets and the regions to look for convos and utterances using additional capabilities - see [here](Botium-Configuration#scripting_xlsx_startrow).

# Scripting Memory

Within a single Botium conversation, it is possible to push some information items to a memory and reuse it later. For example:
  * an eCommerce chatbot tells some kind of "order number" ("Your order number is X-1235123")
  * the Botium script asks the bot later for the order status ("pls tell me the status for X-1235123")

For a conversation step originating from the chatbot, use _$varname_ as a placeholder. The scripting memory is filled from this part of the chatbot output text:

    #bot
    Your order number is $orderNum

For a conversation step originating from the user, again use _$varname_ as a placeholder. The scripting memory will be used to complete the text sent to the chatbot.

    #me
    pls tell me the status for $orderNum

## Scripting memory file

You can reuse the same convo more times with Scripting Memory. This feature depends on SCRIPTING_MEMORYEXPANSION_DELORIG Capability.

### Example 1, 4 convos expanded, dynamic variations

Scripting memory for product

            |$productName
    product1|Bread
    product2|Beer

Scripting memory for order number

                |$orderNumber
    orderNumber1|1
    orderNumber2|100

Convo

    #me
    Hi Bot, i want to order $orderNumber $productName

### Example 2, 3 convos expanded, scripted variations

Scripting memory for order

            |$productName|$orderNumber
    order1  |Bread       |1
    order1  |Beer        |1
    order2  |Beer        |100

Convo

    #me
    Hi Bot, i want to order $orderNumber $productName

## Scripting memory system variables

Some variables like year are initialized by system. They can be set from file, and from convo too, in special cases:

 * $date: Local specific. Example: "2019-3-26"
 * $day_of_month: day of month. Example: "26" if the date is 2019-3-26
 * $day_of_week: day of week. Local specific. Example: "Monday"
 * $month: current month. Local specific. Example: "March"
 * $now: date and time. Local specific. Example: "2019-3-26 11:52:34"
 * $now_ISO: date and time in ISO format. Example: "2019-03-26T10:44:02.882Z"
 * $time: Local specific. Example: "11:51:17"
 * $year: Example: "2019"

 * $random10: 10 digit long random number. Example: "6084037818"
 * $uuid: UUID V1. Example: "2e65c580-4fb4-11e9-b543-bf076857f1d1"



__The scripting memory is enabled by setting the SCRIPTING_ENABLE_MEMORY capability to true__


