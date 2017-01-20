#Client side
+ Client side stuff (lobby stuff, css, html etc) is in **Public** folder


#Server side
+ **engine.js** runs the game for user.

+ Basically it listens for socket events clients send to server, and run the corresponding game Command.

+ All available game commands are specified in **Commands.js**, this is the interface for game logic.


##Example
For example, user want to build a settlement.

In client side:
```javascript
socket.emit('BUILD_SETTLEMENT', relevant_data)
```
Here, 'BUILD_SETTLEMENT' is an socket.io event.

In server side:

In **engine.js**, we do

```javascript
got('BUILD_SETTLEMENT', function(relevant_data){
    Commands.buildSettlement(var1, var2...);
}
```

This listens for 'BUILD_SETTLEMENT' event. (``got`` is a helper function that wraps ``socket.on``, performs logging and optionally additional preprocessing)

For event xxx, there will be a Commands.xxx. 

Socket events and their corresponding data format are specified in **server/engine/document** folder.

**To be consistent, if you add a new socket event, please add it and its data format to document folder**


