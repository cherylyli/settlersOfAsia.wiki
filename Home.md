#Client side
+ Client side stuff (lobby stuff, css, html etc) is in **Public** folder


#Server side
+ **engine.js** runs the game for user.

+ Basically it listens for socket events clients send to server, and run the corresponding game Command.

+ All available game commands are specified in **Commands.js**, this is the interface for game logic.


##Example
For example, user want to build a settlement.

In client side:

    socket.emit('BUILD_SETTLEMENT', relevant-data)

Here, 'BUILD_SETTLEMENT' is an socket.io event.

In server side:

In **engine.js**, we do

    socket.on('BUILD_SETTLEMENT',function(relevant-data){
        Commands.buildSettlement(var1, var2...);
    }

This listens for 'BUILD_SETTLEMENT' event. (We actually use a customized helper function (got), which just wraps the socket.io)

For event xxx, there will be a Commands.xxx. 

Socket events and their corresponding data format are specified in **server/engine/document** folder.

**To be consistent, if you add a new socket event, please add it and its data format to document folder**


