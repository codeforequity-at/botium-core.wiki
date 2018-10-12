## Capabilities for operation mode "watsonconversation"

### WATSON_URL
_Default: "https://gateway.watsonplatform.net/assistant/api"_

### WATSON_VERSION
_Default: "2018-09-20"_

### WATSON_USER * and WATSON_PASSWORD *
Service credentials for your IBM Watson instance - see [here](https://console.bluemix.net/docs/services/watson/getting-started-credentials.html#service-credentials-for-watson-services) how to create them for your IBM Watson account.

### WATSON_WORKSPACE_ID *
The Workspace ID to use. You can find it in the IBM Watson Assistant Dashboard when clicking on "View Details" in the popup menu of a workspace.

### WATSON_USE_INTENT
_Default: false_
If this capability is enabled, Botium will use the resolved intent as text output instead of the actual text output from IBM Watson.

### WATSON_COPY_WORKSPACE
_Default: false_

This capability will copy the Watson workspace and run the Botium script on the new workspace (and delete it afterwards). Typically, when running a large amount of tests on production conversation service, the Watson workspace should not get "polluted" with test data - enabling this capability will prevent that. 
_Attention: as the copied workspace will run through Watson training session, it could take some time until the copied workspace is available. Botium will only continue after training is complete_
