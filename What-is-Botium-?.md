Just as Selenium is about automating web application and Appium is about automating smartphone apps, Botium is about automation of chatbot: a generic way for interacting with chatbot application.

For an introduction, see the [Botium in a nutshell](https://medium.com/@floriantreml/botium-in-a-nutshell-part-1-overview-f8d0ceaf8fb4) blog series.

# Supported Testing Levels - System Testing, Regression Testing, Continous Testing ?

This table gives a rough overview, what testing levels some of the Botium connectors are compatible with.
 
| Container Mode | Test Execution Speed | API vs UI/UX | System Testing | Regression Testing | Continuous Testing | Smoke Testing |
| --- | --- | --- | --- | --- | --- | --- |
| docker | medium | API | ✔ | **~** | ✔ | ✖ |
| dialogflow| fast  | API | ✔ | ✔ | ✔ | ✖ |
| fbdirect | slow | UI/UX | **~** | ✔ | ✖ | ✔ |
| simplerest | fast | API | ✔ | ✔ | ✔ | ✖ |
| watson | fast | API | ✔ | ✔ | ✔ | ✖ |
| webspeech | slow  | UI/UX | ✔ | ✔ | ✖ | ✔ |

# Supported Chatbot technologies

Botium does it's best to support all technologies, APIs and SDKs common in a chatbot developer's world. 
