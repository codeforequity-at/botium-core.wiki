Botium is able to use the [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) for running the test conversations.
* For the user part of the conversation, the Web Speech API outputs voice to the system speaker
* For the chatbot part of the conversation, the Web Speech API listens for voice with the system microphone

Naturally, a browser supporting the SpeechRecognition and the SpeechSynthesis of the Web Speech API is a precondition - see [here](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API#Browser_compatibility) for an overview - a not too old Chrome is a good choice.

## Capabilities for operation mode "webspeech"

### WEBSPEECH_SERVER_PORT
_Default: 46050_

Botium opens up a temporary local web server to inject some Botium code into the browser. The port number can be choosen, but usually the default settings are fine.

### WEBSPEECH_BROWSER_APP

Botium uses the [opn](https://github.com/sindresorhus/opn) library to open the system default application for opening a web site. What browser is actually opened depends on system settings. To force a specific browser to be opened, the "app" option of the opn-library can be changed (for example, "chrome" on Windows).

### WEBSPEECH_CLOSEBROWSER
_Default: true_

Sometimes it can be useful to leave the browser window open after running a test case (attention: when running multiple test cases, lots of browser windows will stay open). Mainly for debugging purposes - you can open the Javascript console of the browser of WebSpeech API is failing.

### WEBSPEECH_LANGUAGE
_Default: "en-US"_

The language to use in speech recognition and speech synthesis.
See:
* https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition/lang
* https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesisUtterance/lang

### WEBSPEECH_PITCH, WEBSPEECH_RATE, WEBSPEECH_VOLUME, WEBSPEECH_VOICE

With these capabilities the SpeechSynthesis can be adapted.
See: 
* https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesisUtterance


