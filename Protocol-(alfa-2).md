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

### 1.2. Response: <a id="gs">GameState</a>

#### Parameters:

* <a href = "#poss">whitePositions </a>
* <a href = "#poss">blackPositions </a>
* <a href = "#cube">cubeValues </a>
* <a href = "#col">color </a>
* <a href = "#turn">turn </a>
* tableName

Example:
{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17, "quantity":3},{"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8, "quantity":3}, {"position":13,"quantity":5}, "position":24,"quantity":2}], "cubeValue":0, "color":"w","tableName": "11s backgammon table created" ,"turn":""},"changeArrayList":[]}

### 1.3. Change: GameStart

Server change state and send name of opponent.

#### Parameters:

* <a href = "#uNmae">enemyUserName</a>

Example:

Отправляется второму игроку: 

{"gameState":{"whitePositions":[{"position":1,"quantity":2},{"position":12,"quantity":5},{"position":17,"quantity":3},{"position":19,"quantity":5}],"blackPositions":[{"position":6,"quantity":5},{"position":8,"quantity":3},{"position":13,"quantity":5},{"position":24,"quantity":2}],"cubeValue":0,"color":"b","tableName":"11s backgammon table created","turn":""},"changeArrayList":[{"enemyUserName":"11"}]}

Отправляется первому игроку:

{"changeArrayList":[{"enemyUserName":"Sam"}]}

## 2. Game

### 2.1. Request: ThrowCube

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>

Example:

{"CLASS_NAME":"ThrowCube"}

### 2.2 Change: CubeValue

Send clients cube's value.

#### Parameters:

* <a href = "#cube"> cubeValues</a>

Example:

{"changeArrayList":[{"cubeValues":11}]}

### 2.3. <a id = "Resp_PossPos">Response: PossiblePositions </a>

Send to client side possible positions

#### Parameters:

* positionQuantity
* <a href="#posPos">possiblePositions</a>

Exapmle:

{"changeArrayList":[{"cubeValues":11},{"possiblePositions":[{"from":1,"to":2},{"from":1,"to":3},{"from":1,"to":4},{"from":1,"to":5},{"from":12,"to":14},{"from":12,"to":15},{"from":12,"to":16},{"from":17,"to":18},{"from":17,"to":19},{"from":17,"to":20},{"from":17,"to":21},{"from":19,"to":20},{"from":19,"to":21},{"from":19,"to":22},{"from":19,"to":23}],"positionQuantity":15}]}


### 2.4.Request: MoveAction

Client side send old and new chip's position

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href ="#posPos"> Positions </a>

Example:

{"CLASS_NAME":"MoveAction", "from": 3, "to":6}

### 2.5. Response: Move

Server send to client side table's changes. Client side moves chip.

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#posPos">Positions</a>

Example:

{"changeArrayList":[{"from":3, "to":6}]}


### 2.8. Response: Final

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#uName"> userName </a>: name of winner 
* color

Exapmle:

{"changeArrayList":[{"Name":"Ivan", "color":"w"}]}

### 2.9. Response: ErrorMessage
Impossible action

* <a href = "#cl_nm">CLASS_NAME</a>
* code
* message

Example:

{"CLASS_NAME":"ErrorMessage", "code":"2", "message":"you can not throw cubes"}
## 3. New game

## 4. Elements

#### <a id="cl_nm">CLASS_NAME </a>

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

0 - white wait point.

25 - black wait point.

Для вывода фишки из игры клиент должен отправить фишку в противоположный по цвету wait point

#### <a id = "posPos"> Positions </a>

* <a href= "#pos">from</a> - первая позиция
* <a href= "#pos">to</a> - последующая позиция




#### <a id = "col"> Color </a>

Color of chip.

* w - white chip.
* b - black chip.



## 5. Support messages

### 5.1 Request: TestThrowCube

Answer on this request is <a href = "#Resp_PossPos">PossiblePosition </a>.
This request cancel throwing dices on server and specifies the cube values for calculation of possible position.
#### Parametrs:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#cube"> cubeValues</a> 

{"CLASS_NAME":"TestThrowCube", "cubeValues":56} 
