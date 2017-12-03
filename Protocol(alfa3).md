Описание работы приложения:

Клиент отправляет серверу Enter;

Сервер отправляет клиенту GameState

* Action
* бросок кубика
* Возможные ходы
* Перемещение фишек
* Ошибки (если имеются)
* Оповещения о состояниях активного игрока
* Сообщение о победителе

## 0. Структура ответа

### PackageMessage

На любой запрос клиента, ему приходит данное сообщение, которое содержит определенные изменения игры, находящиеся в Change

#### Параметры:
* <a id="gs">GameState</a>
* Change[]

Example: 

Такое сообщение отправляется первому пользователю, когда заходит второй игрок, и сигнализирует о начале игры

 {"changeArrayList":[{"enemyUserName":"Sam"}]}

Такое сообщение отправляется второму игроку, когда он заходит, сообщение уже содержит имя первого игрока, что говорит о начале игры.

{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17,"quantity":3},{"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8,"quantity":3},{"position":13,"quantity":5},{"position":24,"quantity":2}],"cubeValue":0,"color":"b","tableName":"Toms backgammon table created","turn":""},"changeArrayList":[{"enemyUserName":"Tom"}]}


## 1. Entering to game.

### 1.1. Action: Enter

Клиент отправляет данный запрос для входа в игру

#### Parameters:
* <a href = "#cl_nm">CLASS_NAME </a>
* <a href = "#uName">myUserName </a>


Example:  {"CLASS_NAME": "Enter", "myUserName": "Ivan"}

### 1.2. Response: 

<a id="gs">GameState</a>

#### Parameters:

* <a href = "#poss">whitePositions </a>
* <a href = "#poss">blackPositions </a>
* <a href = "#cube">cubeValues </a>
* <a href = "#col">color </a>
* <a href = "#turn">turn </a>
* <a href = "#stateChange">stateChange </a>
* tableName

Changes: 

<a href = "#gStart">GameStart </a>

Example:

Отправляется первому игроку:

GameState

{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17, "quantity":3},{"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8, "quantity":3}, {"position":13,"quantity":5}, "position":24,"quantity":2}], "cubeValue":0, "color":"w","tableName": "11s backgammon table created" ,"turn":"", stateChange='StateChange{activePlayerCode=0, activePlayerName='11'},"changeArrayList":[]}

Отправляется второму игроку: 

GameState+GameStart

{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17,"quantity":3},{"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8,"quantity":3},{"position":13,"quantity":5},{"position":24,"quantity":2}],"cubeValue":0,"color":"b","tableName":"11s backgammon table created","turn":""},"changeArrayList":[{"enemyUserName":"11"}]}

Отправляется первому игроку:

GameStart

{"changeArrayList":[{"enemyUserName":"Sam"}]}


## 2. Game

### 2.1. Request: ThrowCube

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>

Example:

{"CLASS_NAME":"ThrowCube"}

### 2.2 Response

Changes: 

<a href = "#cValue">CubeValue</a> - обоим игрокам

<a href = "#sChange">StateChange</a> - обоим игрокам

<a href = "#pMoves">PossibleMoves</a> - активному игроку


### 2.4.Request: MoveAction

На сервер отправляется запрос о перемещении фишки из определенной ячейки (from) и используемого кубика (cubeValue). На основании этих переменных формируется переменная to для хода. Если такого значения кубика нету у игрока - ошибка; Если пытается сходить игрок не имеющий соответствующего состояния - ошибка; Не в свой ход - ошибка.  

Client side send old and new chip's position

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href ="#posPos"> from </a>
* cubeValue

Example:

{"CLASS_NAME":"MoveAction", "from": 3, 'cubeValue': 3}

### 2.5. Response:

Changes:

<a href = "#move">Move</a> - неактивному игрока

<a href = "#sChange"> StateChange </a> - обоим игрокам

<a href = "#pMoves">PossibleMoves</a> - активному игроку

<a href = "#final"> Final </a> - обоим игрокам

moveBar - обоим игрокам

### 2.8. Response: ErrorMessage
Impossible action

* <a href = "#cl_nm">CLASS_NAME</a>
* code
* message

Example:

{"CLASS_NAME":"ErrorMessage", "code":"2", "message":"you can not throw cubes"}


## 3. New game

## 4. Changes

### 4.1. <a id = "gStart">GameStart </a>

Server change state and send name of opponent.

#### Parameters:

* <a href = "#uNmae">enemyUserName</a>

Example:

{"changeArrayList":[{"enemyUserName":"Sam"}]}


### 4.2. <a id = "cValue">CubeValue </a>

#### Parameters:

* <a href = "#cube"> cubeValues</a>

Example:

{"changeArrayList":[{"cubeValues":11}]}


### 4.3. <a id = "StateChange">StateChange</a>

Передает цвет, имя и состояние активного игрока.

Example:
{"activePlayerCode":2,"activePlayerName":"Player1","activePlayerColor":"w","CLASS_NAME":"StateChange"}

### 4.4. <a id = "mBar"> MoveBar </a>


#### Parameters:


* <a href = "#posPos">color</a>

* <a href = "#col">from</a>

Example:

{"changeArrayList":[{"color":w, "from":6}]}

### 4.5. <a id = "move">Move </a>

#### Parameters:

* <a href = "#posPos">from</a>
* <a href = "#posPos">to</a>

Example:

{"changeArrayList":[{"from":3, "to":6}]}


### 4.6. <a id = "cCounter"> ChipCounter </a>

#### Parameters:

blackChipCounter - количество выведенных из игры черных фишек
whiteChipCounter - количество выведенных из игры белых фишек


{"blackChipCounter":0,"whiteChipCounter":1,"CLASS_NAME":"ChipCounter"}


### 4.7. <a id = "final">Final </a>

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#uName"> userName </a>: name of winner 
* <a href = "#col">color </a>

Exapmle:

{"changeArrayList":[{"Name":"Ivan", "color":"w"}]}

### 4.8. <a id = "pMoves"> PossibleMoves </a>

{"changeArrayList":[null,{"moves":[{"from":1,"to":7,"CLASS_NAME":"Move"},{"from":12,"to":18,"CLASS_NAME":"Move"},{"from":17,"to":23,"CLASS_NAME":"Move"}],"movesQuantity":3,"CLASS_NAME":"PossibleMoves"}],"CLASS_NAME":"PackageMessage"}



## 5. Elements

### <a id="cl_nm">CLASS_NAME </a>

String.

Define information about sent message.

Name of request is identically to value in CLASS_NAME field.

Server use this field for parsing JSON object.

#### <a id="uName"> userName </a>

String

Name of the user.

#### <a id="poss"> Positon and chips </a>

* position - number of cell
* quantity - of chips in the cell

#### <a id="cube"> cubeValues</a> 

Whole two-valued number.

Number contain information about values on cubes: first numeral is first cube's value, second - other cube's value

#### <a id="pos"> Position </a>

Whole number from 0 to 25:

0 - бар для белых фишек - white wait point.

25 - бар для черных фишек - black wait point.

#### <a id = "posPos"> Positions </a>

* <a href= "#pos">from</a> - первая позиция
* <a href= "#pos">to</a> - последующая позиция




#### <a id = "col"> Color </a>

Color of chip.

* w - white chip.
* b - black chip.

#### GameError

Игровые ошибки

* UNKNOWN_REQUEST - (0, "Unknown request"); Неизвестный запрос
* INCORRECT_REQUEST - (1, "Incorrect request"); Некорректный запрос
* UNABLE_THROW_DICES - (2, "You can not throw dices now"); Вы не можете бросить кости сейчас
* UNABLE_TURN - (3, "It is not your turn now"); Сейчас не ваш ход
* UNABLE_MOVE - (4, "You can not do this move"); Вы не можете сделать этот ход
* INCORRECT_NAME - (5, "You can not choose this name"); Вы не можете выбрать это имя
* PLAYER_CAME_OUT - (6, "Your opponent came out"); Ваш оппонент вышел 
* CANT_REENTER - (7, "You can not re-enter"); Вы не можете повторно отправить Enter

#### Состояния:

* waiting_turn - 0 - ожидание хода
* waiting_throw_dice - 1 - ожидание броска кубика
* waiting_move_chip - 2 - ожидание перемещения фишки
* the_final - 3 - конец игры
    


## 6. Support messages

### 6.1 Request: TestThrowCube

This request cancel throwing dices on server and specifies the cube values for calculation of possible position.
#### Parametrs:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#cube"> cubeValues</a> 

{"CLASS_NAME":"TestThrowCube", "cubeValues":56} 

### 2.2 Response

Response changes: 

<a href = "#cValue">CubeValue</a> - обоим игрокам

<a href = "#sChange">StateChange</a> - обоим игрокам

<a href = "#pMoves">PossibleMoves</a> - активному игроку



## 7. Пример общения:

Enter: user1name tries to connect

Enter: SERVER SENT TO user1name: PackageMessage{gameState=GameState{whitePositions=[ChipsPosition{position=1, quantity=2, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=12, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=17, quantity=3, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=19, quantity=5, CLASS_NAME='ChipsPosition'}], blackPositions=[ChipsPosition{position=6, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=8, quantity=3, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=13, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=24, quantity=2, CLASS_NAME='ChipsPosition'}], cubeValue=0, color=w, tableName='user1names backgammon table created', turn='', stateChange='StateChange{activePlayerName: user1name, activePlayerCode: 0, turnSkipped: false, CLASS_NAME: StateChange}', CLASS_NAME='GameState'}, changeArrayList=[], CLASS_NAME='PackageMessage'}

Enter: user2name tries to connect

Enter: SERVER SENT TO user2name: PackageMessage{gameState=GameState{whitePositions=[ChipsPosition{position=1, quantity=2, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=12, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=17, quantity=3, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=19, quantity=5, CLASS_NAME='ChipsPosition'}], blackPositions=[ChipsPosition{position=6, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=8, quantity=3, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=13, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=24, quantity=2, CLASS_NAME='ChipsPosition'}], cubeValue=0, color=b, tableName='user1names backgammon table created', turn='', stateChange='StateChange{activePlayerName: user1name, activePlayerCode: 1, turnSkipped: false, CLASS_NAME: StateChange}', CLASS_NAME='GameState'}, changeArrayList=[GameStart{enemyUserName='user1name', CLASS_NAME='GameStart'}, StateChange{activePlayerName: user1name, activePlayerCode: 1, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

Player sendMessage: TO PLAYER user1name: PackageMessage{gameState=null, changeArrayList=[GameStart{enemyUserName='user2name', CLASS_NAME='GameStart'}, StateChange{activePlayerName: user1name, activePlayerCode: 1, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

Enter: user3name tries to connect

Enter: SERVER SENT TO user3name: PackageMessage{gameState=GameState{whitePositions=[ChipsPosition{position=1, quantity=2, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=12, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=17, quantity=3, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=19, quantity=5, CLASS_NAME='ChipsPosition'}], blackPositions=[ChipsPosition{position=6, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=8, quantity=3, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=13, quantity=5, CLASS_NAME='ChipsPosition'}, ChipsPosition{position=24, quantity=2, CLASS_NAME='ChipsPosition'}], cubeValue=0, color=w, tableName='user3names backgammon table created', turn='', stateChange='StateChange{activePlayerName: user3name, activePlayerCode: 0, turnSkipped: false, CLASS_NAME: StateChange}', CLASS_NAME='GameState'}, changeArrayList=[], CLASS_NAME='PackageMessage'}

MoveAction: user1name move chip from 0 cubeValue 1

MoveAction: SERVER SENT TO user1name: ErrorMessage{code=3, message='It is not your turn now'}
TestThrowCube: SERVER SENT TO user2name: ErrorMessage{code=3, message='It is not your turn now'}

ThrowCube: user2name is throwing dices

ThrowCube: SERVER SENT TO user2name: ErrorMessage{code=3, message='It is not your turn now'}

TestThrowCube: Player user1name ask to calculate possible position for values 1 and 2

Player sendMessage: TO PLAYER user2name: PackageMessage{gameState=null, changeArrayList=[CubeValue{cubeValues=12, CLASS_NAME='CubeValue'}, StateChange{activePlayerName: user1name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

TestThrowCube: SERVER SENT TO user1name: PackageMessage{gameState=null, changeArrayList=[CubeValue{cubeValues=12, CLASS_NAME='CubeValue'}, StateChange{activePlayerName: user1name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}, PossibleMoves{moves=[Move{from=1, to=2, CLASS_NAME='Move'}, Move{from=17, to=18, CLASS_NAME='Move'}, Move{from=19, to=20, CLASS_NAME='Move'}, Move{from=1, to=3, CLASS_NAME='Move'}, Move{from=12, to=14, CLASS_NAME='Move'}, Move{from=17, to=19, CLASS_NAME='Move'}, Move{from=19, to=21, CLASS_NAME='Move'}], movesQuantity=7, CLASS_NAME='PossibleMoves'}], CLASS_NAME='PackageMessage'}

TestThrowCube: SERVER SENT TO user1name: ErrorMessage{code=2, message='You can not throw dices now'}

TestThrowCube: SERVER SENT TO user2name: ErrorMessage{code=3, message='It is not your turn now'}

MoveAction: user2name move chip from 0 cubeValue 1

MoveAction: SERVER SENT TO user2name: ErrorMessage{code=3, message='It is not your turn now'}

MoveAction: user1name move chip from 1 cubeValue 3

MoveAction: SERVER SENT TO user1name: ErrorMessage{code=4, message='You can not do this move'}

MoveAction: user1name move chip from 1 cubeValue 2

Player sendMessage: TO PLAYER user2name: PackageMessage{gameState=null, changeArrayList=[Move{from=1, to=3, CLASS_NAME='Move'}, StateChange{activePlayerName: user1name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

MoveAction: SERVER SENT TO user1name: PackageMessage{gameState=null, changeArrayList=[PossibleMoves{moves=[Move{from=1, to=2, CLASS_NAME='Move'}, Move{from=3, to=4, CLASS_NAME='Move'}, Move{from=17, to=18, CLASS_NAME='Move'}, Move{from=19, to=20, CLASS_NAME='Move'}], movesQuantity=4, CLASS_NAME='PossibleMoves'}, StateChange{activePlayerName: user1name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

MoveAction: user1name move chip from 1 cubeValue 1

Player sendMessage: TO PLAYER user2name: PackageMessage{gameState=null, changeArrayList=[Move{from=1, to=2, CLASS_NAME='Move'}, StateChange{activePlayerName: user2name, activePlayerCode: 1, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

MoveAction: SERVER SENT TO user1name: PackageMessage{gameState=null, changeArrayList=[StateChange{activePlayerName: user2name, activePlayerCode: 1, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

PackageMessage: Message has not this change

TestThrowCube: Player user2name ask to calculate possible position for values 5 and 6

Player sendMessage: TO PLAYER user1name: PackageMessage{gameState=null, changeArrayList=[CubeValue{cubeValues=56, CLASS_NAME='CubeValue'}, StateChange{activePlayerName: user2name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

TestThrowCube: SERVER SENT TO user2name: PackageMessage{gameState=null, changeArrayList=[CubeValue{cubeValues=56, CLASS_NAME='CubeValue'}, StateChange{activePlayerName: user2name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}, PossibleMoves{moves=[Move{from=6, to=1, CLASS_NAME='Move'}, Move{from=8, to=3, CLASS_NAME='Move'}, Move{from=13, to=8, CLASS_NAME='Move'}, Move{from=8, to=2, CLASS_NAME='Move'}, Move{from=13, to=7, CLASS_NAME='Move'}, Move{from=24, to=18, CLASS_NAME='Move'}], movesQuantity=6, CLASS_NAME='PossibleMoves'}], CLASS_NAME='PackageMessage'}

MoveAction: user2name move chip from 8 cubeValue 5

Player sendMessage: TO PLAYER user1name: PackageMessage{gameState=null, changeArrayList=[MoveBar{color=w, from=3, CLASS_NAME='MoveBar'}, Move{from=8, to=3, CLASS_NAME='Move'}, StateChange{activePlayerName: user2name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

MoveAction: SERVER SENT TO user2name: PackageMessage{gameState=null, changeArrayList=[MoveBar{color=w, from=3, CLASS_NAME='MoveBar'}, PossibleMoves{moves=[Move{from=8, to=2, CLASS_NAME='Move'}, Move{from=13, to=7, CLASS_NAME='Move'}, Move{from=24, to=18, CLASS_NAME='Move'}], movesQuantity=3, CLASS_NAME='PossibleMoves'}, StateChange{activePlayerName: user2name, activePlayerCode: 2, turnSkipped: false, CLASS_NAME: StateChange}], CLASS_NAME='PackageMessage'}

