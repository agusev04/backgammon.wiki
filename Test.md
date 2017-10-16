1. Entering to game. 
1.1. Request: EnterMessege
To enter game client side send EnterMessege JSON object
Parameters:
* CLASS_NAME
* userName

Example:
{"CLASS_NAME": "EnterMessege", "userName": "Ivan"}

1.2. Response: GameState
Server send client's chips' color and position.
Parameters:
* CLASS_NAME
* chips' color (see below)
* chips' position (see below)

Example:
{"CLASS_NAME": "GameState", "color":1, "position": ?????????}

1.3. Response: GameStart
Server send users name's opponent.
Parameters:
* CLASS_NAME
* opponent's name

Example:
{"CLASS_NAME":"GameStart", "userName":"Bill"} //Object is equal EnterMessage (CLASS_NAMEs are dif)

2. Game
2.1. Request: ThrowCube
Parameters:
* CLASS_NAME

Example:
{"CLASS_NAME":"ThrowCube"}
Server: CUBE’S VALUE
2.2 Re
Client: MOVESCHIP
Server: CHANGETABLE
Server: FINALMESSAGE

Client: SOLUTION
