## 1. Entering to game.


### 1.1. Request: Enter

To enter game client side send Enter JSON object

#### Parameters:
* <a href = "#cl_nm">CLASS_NAME </a>
* <a href = "#uName">myUserName </a>


Example:  {"CLASS_NAME": "GameState", "myUserName": "Ivan"}

### 1.2. Response: <a id="gs">GameState</a>

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#poss">whitePositions </a>
* <a href = "#poss">blackPositions </a>
* <a href = "#cube">cubeValues </a>
* <a href = "#col">color </a>
* <a href = "#turn">turn </a>
* tableName

Example: {"CLASS_NAME": "GameState", "whitePositions": [ 103, 305, 2404, 2103 ], "blackPositions":[ 403, 905, 1803, 1604 ] , "cubeValues": 0, "color": 0, "turn": "Ivan", "tableName":"BILLs backgammon table created"}

### 1.3. Response: GameStart

Server change state and send name of opponent.

#### Parameters:
* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#uNmae">enemyUserName</a>

Example:

{"CLASS_NAME":"GameStart", "enemyUserName":"Bill"} 

## 2. Game

### 2.1. Request: ThrowCube

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>

Example:

{"CLASS_NAME":"ThrowCube"}

### 2.2 Response: CubeValue

Send clients cube's value.

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#cube"> cubeValues</a>

Example:

{"CLASS_NAME": "CubeValue", "cubeValues":56}

### 2.3. <a id = "Resp_PossPos">Response: PossiblePositions </a>

Send to client side possible positions

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* positionQuantity
* <a href="#posPos">possiblePositions</a>

Exapmle:

{"CLASS_NAME":"PossiblePositions", "positionQuantity": 4, "possiblePositions": [ [504],[405],[609], [2023] ]}

### 2.4.Request: MoveChip

Client side send old and new chip's position

 //как ведет себя клиент игрока, который ходит? он меняет игровое поле у себя или ждет изменений от сервера?????

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href ="#posPos"> Positions </a>

Example:

{"CLASS_NAME":"MoveChip", "Positions": 306}

### 2.5. Response: ChangeTable

Server send to client side table's changes. Client side moves chip.

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#posPos">Positions</a>

Example:

{"CLASS_NAME":"ChangeTable", "Positions": 306} 

### 2.6 Response: YourTurn

#### Parametrs:

* <a href = "#cl_nm">CLASS_NAME</a>

{"CLASS_NAME":"YourTurn"} 

### 2.7 Response: OpponentTurn

#### Parametrs:

* <a href = "#cl_nm">CLASS_NAME</a>

{"CLASS_NAME":"OpponentTurn"} 


### 2.8. Response: Final

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#uName"> userName </a>: name of winner 

Exapmle:

{"CLASS_NAME":"Final", "userName": "Bill"} 

### 2.9. Response: Error
Impossible action

* <a href = "#cl_nm">CLASS_NAME</a>
* code
* message

Example:

{"CLASS_NAME":"Error", "code":"2", "message":"you can not throw cubes"}
## 3. New game

### 3.1 Request: Solution

#### Parameters:

* <a href = "#cl_nm">CLASS_NAME</a>
* solution: boolean

Exapmle:

{"CLASS_NAME":"Solution", "solution": true} 

### 3.2 Response: <a href="#gs">GameState</a>

## 4. Elements

#### <a id="cl_nm">CLASS_NAME </a>

String.

Define information about sent message.

Name of response/request is identically to value in CLASS_NAME field.

Server use this field for parsing JSON object.

#### <a id="uName"> userName </a>

String

Name of the user.

#### <a id="poss"> Positon and chips </a>

Array of whole three- or two-valued numbers.

Number contain information about quantity of chips in concrete field

General form: XXYY

* XX - <a href="#pos">position </a> (field).

* YY - quantity.

#### <a id="cube"> cubeValues</a> 

Whole two-valued number.

Number contain information about values on cubes: first numeral is first cube's value, second - other cube's value

#### <a id="pos"> Position </a>

Whole number from 0 to 27:

0 - white end point.

25 - black end point.

26 - white wait point.

27 - black wait point

#### <a id = "posPos"> Positions </a>

Array of whole four-valued of three-valued numbers.

Number contain information about values of move. first two numeral is old position, second two numeral is new position.

General form: XXYY

* XX - old <a href= "#pos">position</a>.

* YY - new <a href = "#pos">position</a>.

Example: 504: old position - 5, new position - 4.

#### <a id = "col"> Color </a>

Color of chip.

* 0 - white chip.
* 1 - black chip.

####  <a id = "turn"> Turn</a>

String. Containe name of mover.

## 5. Support messages

### 5.1 Request: TestThrowCube

Answer on this request is <a href = "#Resp_PossPos">PossiblePosition </a>.
This request cancel throwing dices on server and specifies the cube values for calculation of possible position.
#### Parametrs:

* <a href = "#cl_nm">CLASS_NAME</a>
* <a href = "#cube"> cubeValues</a> 

{"CLASS_NAME":"TestThrowCube", "cubeValues":56} 
