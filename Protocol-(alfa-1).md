## 1. Entering to game.


### 1.1. Request: EnterMessege

To enter game client side send EnterMessage JSON object

#### Parameters:
* CLASS_NAME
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

{"CLASS_NAME":"PossiblePosition", "positionQuantity": 3, "possiblePositions": [ [5,4],[4,5],[6,9] ]}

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

Server send to client side table's changes. Client side moves chips.

#### Parameters:

* CLASS_NAME
* oldPosition
* newPosition

Exapmle:

{"CLASS_NAME":"ChangeTable", "oldPosition": 3, "newPosition": 6} 

// клиент и сервер отсылают друг другу одинаковые

// пакеты. можно объединить и сделать CLASS_NAME одинаковым????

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
