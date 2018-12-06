* Info.plist

Registers a document event handler:
-----------------------------------
document.addEventListener("DOMContentLoaded", function(event) {
    safari.extension.dispatchMessage("Hello World!");
});

Access Resources Within Your App Extension’s Bundle
---------------------------------------------------
var newElement = document.createElement("img");
newElement.src = safari.extension.baseURI + "myDog.jpeg";

Pass messages between the injected script and the app extension
----------------------------------------------------------------
Content script - send msg
=========================

>> Send Messages to the App Extension
safari.extension.dispatchMessage("InterestingMessage",  { "key": "value" });

>> Receive Messages from the App Extension
safari.self.addEventListener("message", handleMessage);
function handleMessage(event) {
    console.log(event.name);
    console.log(event.message);
}