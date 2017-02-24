Format: **Tag Name** [emitted By Server or Client] [parameters example]  description
* **JOIN_ROOM** [C] [..] <br />a user joins a room
* **JOIN_ROOM_SUCCESS** [S] [room object] <br />the user joined room successfully
* **MAP_CONFIG** [C] [{'scenario':'Heading For New Shores'}]<br /> the room owner set the scenario when creating the room, server replies with **JOIN_ROOM_SUCCESS**
* **NEW_PLAYER_JOINED** [S] [room object] <br />a new player just joined the room
* **GAME_START** [S] [room object] <br/>enough players in the room, the game starts
