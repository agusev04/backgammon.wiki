## 1. Entering to game.


### 1.1. Request: EnterMessege

To enter game client side send EnterMessage JSON object

#### Parameters:
* <a href = "#cl_nm">CLASS_NAME </a>
* userName

Example:

{"CLASS_NAME": "EnterMessege", "userName": "Ivan"}

### 1.2. Response: <a id="gs">GameState</a>

Server send client's chips' color and position.

#### Parameters:

* CLASS_NAME
* myPositions 
* enemyPositions 

Example:

{"CLASS_NAME": "GameState", "myPositions": ?????????, "enemyPositions":?????????} 

Михаил, как можно представить позиции? можно пятнадцать значений кинуть, которые будут повторятся 1, 1, 1, 2, 2,2 и тд. можно кидать массив из элементов: позиция-число фишек в ней. можно элемент закодировать допустим так 2403 - 24 позиция, 3 фишки

### 1.3. Response: GameStart

Server send to users name's opponent.

#### Parameters:
* CLASS_NAME
* userName

Example:

{"CLASS_NAME":"GameStart", "userName":"Bill"} 

## 2. Game

### 2.1. Request: ThrowCube

#### Parameters:

* CLASS_NAME

Example:

{"CLASS_NAME":"ThrowCube"}

### 2.2 Response: CubeValue

Send clients cube's value.

#### Parameters:

* CLASS_NAME
* cubeValue1
* cubeValue2

Example:

{"CLASS_NAME": "CubeValue", "cubeValue1":5, "cubeValue2":5}

### 2.3. Response: PossiblePositions

Send to client side possible positions

#### Parameters:

* CLASS_NAME
* positionQuantity
* possiblePositions

Exapmle:

{"CLASS_NAME":"PossiblePositions", "positionQuantity": 3, "possiblePositions": [ [5,4],[4,5],[6,9] ]}

### 2.4.Request: MoveChip

Client side send old and new chip's position

 //как ведет себя клиент игрока, который ходит? он меняет игровое поле у себя или ждет изменений от сервера?????

#### Parameters:

* CLASS_NAME
* oldPosition
* newPosition

Exapmle:

{"CLASS_NAME":"MoveChip", "oldPosition": 3, "newPosition": 6}

### 2.5. Response: ChangeTable

Server send to client side table's changes. Client side moves chip.

#### Parameters:

* CLASS_NAME
* oldPosition
* newPosition

Exapmle:

{"CLASS_NAME":"ChangeTable", "oldPosition": 3, "newPosition": 6} 

### 2.3. Response: FinalMessage

#### Parameters:

* CLASS_NAME
* userName: name of winner 

Exapmle:

{"CLASS_NAME":"FinalMessage", "userName": "Bill"} 

## 3. New game

### 3.1 Request: SolutionMessage

#### Parameters:

* CLASS_NAME
* solution: yes or no

Exapmle:

{"CLASS_NAME":"SolutionMessage", "solution": yes} 

### 3.2 Response: <a href="#gs">GameState</a>

## 4. Elements

#### <a id="cl_nm">CLASS_NAME </a>

String.

Define information about sent message.

Name of response/request is identically to value in CLASS_NAME field.

Server use this field for parsing JSON object.

#### <a id="uName"> userName </a>

String

Can contain utf-8 chars.

Name of the user.

#### <a id="poss"> Positions </a>

Array of whole three- or two-valued numbers.

Number contain information about quantity of chips in concrete field

General form: XXY

XX - position (field).

Y - quantity.

#### <a id="cube"> cubeValue</a> 

Whole two-valued number.

Number contain information about values on cubes: first numeral is first cube's value, second - other cube's value

#### <a id="pos"> Position </a>

Whole number from 0 to 27:

0 - white end point.

25 - black end point.

26 - white wait point.

27 - black wait point

#### <a id = "posPos"> Possible Positions </a>

Array of whole four-valued of three-valued numbers.

Number contain information about values of move. first two numeral is old position, second two numeral is new position.

General form: XXYY

XX - old position.

YY - new position.

Example: 504 - old position - 5, new position 4.