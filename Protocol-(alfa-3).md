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

Change: GameStart

Example:

Отправляется первому игроку:

<a href = "#gState">GameState </a>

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

Change: 

CubeValue - обоим игрокам

StateChange - обоим игрокам

PossibleMove - активному игроку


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

Change:

Move - неактивному игрока

StateChange - обоим игрокам

PossiblePosition - активному игроку

Final - обоим игрокам

moveBar - обоим игрокам


### 2.6. Response: PossiblePosition

{"changeArrayList":[null,{"moves":[{"from":1,"to":7,"CLASS_NAME":"Move"},{"from":12,"to":18,"CLASS_NAME":"Move"},{"from":17,"to":23,"CLASS_NAME":"Move"}],"movesQuantity":3,"CLASS_NAME":"PossibleMoves"}],"CLASS_NAME":"PackageMessage"}



### 2.7. Response: Final



### 2.8. Response: ErrorMessage
Impossible action

* <a href = "#cl_nm">CLASS_NAME</a>
* code
* message

Example:

{"CLASS_NAME":"ErrorMessage", "code":"2", "message":"you can not throw cubes"}

### 2.9 Change: ChangeState 
Передает цвет, имя и состояние активного игрока.

Example:
{"activePlayerCode":2,"activePlayerName":"Player1","activePlayerColor":"w","CLASS_NAME":"StateChange"}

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

* <a href = "#posPos">from</a>

Example:

{"changeArrayList":[{"color":w, "from":6}]}

### 4.5. <a id = "move">Move </a>

#### Parameters:

* <a href = "#posPos">Positions</a>

Example:

{"changeArrayList":[{"from":3, "to":6}]}


### 4.6. <a id = "cCounter> ChipCounter </a>

#### Parameters:

blackChipCounter - количество выведенных из игры черных фишек
whiteChipCounter - количество выведенных из игры белых фишек


{"blackChipCounter":0,"whiteChipCounter":1,"CLASS_NAME":"ChipCounter"}


### 4.7. <a id = "final">Final </a>

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#uName"> userName </a>: name of winner 
* color

Exapmle:

{"changeArrayList":[{"Name":"Ivan", "color":"w"}]}

### 4.8. < a id = "pMoves">PossibleMoves</a>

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

Для вывода фишки из игры клиент должен отправить фишку в противоположный по цвету бар (wait point)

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

Answer on this request is <a href = "#Resp_PossPos">PossiblePosition </a>.
This request cancel throwing dices on server and specifies the cube values for calculation of possible position.
#### Parametrs:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#cube"> cubeValues</a> 

{"CLASS_NAME":"TestThrowCube", "cubeValues":56} 

## 7. Пример общения:

RESPONSE - отправляется тому, кто отправил запрос

ASYNCHRONOUS MESSAGE - отправляется второму игроку.

REQUEST:{"myUserName":"11","CLASS_NAME":"Enter"}

RESPONSE:{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17,"quantity":3}, {"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8,"quantity":3}, {"position":13,"quantity":5},{"position":24,"quantity":2}], "cubeValue":0,"color":"w", "tableName":"11s backgammon table created","turn":""},"changeArrayList":[]}

REQUEST:{"myUserName":"user 2","CLASS_NAME":"Enter"}

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[{"enemyUserName":"user 2"}]}

RESPONSE:{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17,"quantity":3}, {"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8,"quantity":3},{"position":13,"quantity":5},{"position":24,"quantity":2}],"cubeValue":0,"color":"b" ,"tableName":"11s backgammon table created","turn":""},"changeArrayList":[{"enemyUserName":"11"}]}

REQUEST:{"cubeValue":12,"CLASS_NAME":"TestThrowCube"}

TestThrowCube: Player 11 ask to calculate possible position for values 1 and 2

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[{"cubeValues":12},{"code":2,"activePlayerName":"11"}]} // неактивному игроку пришла инфа о том, чей ход, и значения кубиков

RESPONSE:{"changeArrayList":[{"cubeValues":12},{"code":2,"activePlayerName":"11"}]} // активному игроку пришла инфа о том, чей ход, и значения кубиков

REQUEST:{"from":1,"to":2,"CLASS_NAME":"MoveAction"}

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[null,{"from":1,"to":2}]} // неактивному игроку пришла инфа перемещениях активного

RESPONSE:{"changeArrayList":[null]}

REQUEST:{"from":2,"to":4,"CLASS_NAME":"MoveAction"}

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[{"code":1,"activePlayerName":"user 2"},{"from":2,"to":4}]} //неактивному игроку пришла инфа о том, чей ход, и перемещение фишек

RESPONSE:{"changeArrayList":[{"code":1,"activePlayerName":"user 2"}]} //активному игроку пришла инфа о том, чей ход

REQUEST:{"cubeValue":23,"CLASS_NAME":"TestThrowCube"}

TestThrowCube: Player user 2 ask to calculate possible position for values 2 and 3

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[{"cubeValues":23},{"code":2,"activePlayerName":"user 2"}]}

RESPONSE:{"changeArrayList":[{"cubeValues":23},{"code":2,"activePlayerName":"user 2"}]}

REQUEST:{"from":1,"to":3,"CLASS_NAME":"MoveAction"}

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[null,{"from":1,"to":3}]}

RESPONSE:{"changeArrayList":[null]}

REQUEST:{"from":1,"to":5,"CLASS_NAME":"MoveAction"}

SEND ASYNCHRONOUS MESSAGE {"changeArrayList":[{"code":1,"activePlayerName":"11"},{"from":1,"to":5}]}

RESPONSE:{"changeArrayList":[{"code":1,"activePlayerName":"11"}]}