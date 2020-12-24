The final solution is made up with a visual client implemented with C# language. It's a desktop application for Windows operating systems using WPF (Windows Presentation Foundation). From the server's perspective, it was implemented according to the requirements outlined in the previous section (RestAPI services and GO as programming language).


# Server Architecture
For the server, a layer architecture was implemented, exposed as RestAPI services. The following chart shows the structure of the solution.

![](https://github.com/mguerrini/minesweeper-api/blob/main/docs/images/LayersView.png)

 

## Controller Layer
The outer layer, exposed in order to be accessible to external clients. It's in charge of receiving requests and transform input data into entities known by the service layer. As shown in the chart, it only interacts with the cross components and the service layer. It also performs a basic validation of the data received.


## Service Layer
It's in charge of coordinating the resolution of the system requirements with the different business components. 


## Domain Model
In this layer, the entities that represent the domain in question (Minesweeper) are modelled with clearly defined responsibilities. They are in charge of the business logics.


## Data Access Layer (DAL)
It's in charge of resolving the interaction with external components, in this case the different types of persistence. However, there could be other components that call to external APIs so as to obtain referential data.


## Shared Layer
This layer contains the entities that are shared or known by all the layers. There are typically DTOs, plain data, enums, etc.


## Common Layer
This layer contains external libraries used, frameworks, base components, etc. (i.e., components that support the solution in general.)


# Conceptual View
The design of the different layers will be shown in detail with a class diagram, specifying their relationships and operations. The following charts show the conceptual views of the different layers.

In general, the charts are easy to understand, but in some cases, they will be described more thoroughly for a better understanding.


## Shared view

![](https://github.com/mguerrini/minesweeper-api/blob/main/docs/images/SharedView.png)

As shown in the image, they are data-only entities; they have very little or no behavior. They are entities that travel across layers.

### Description

#### GameData class:
This entity contains data of the game, which can have 4 possible states:

**Created:** The game has been created but no action has been performed on the board so far, so time hasn't started running yet.

**Playing:** It indicates the game started but isn't over yet. In the _Created_ state, when some action is performed on the board, it changes to the _Playing_ state and the start time is set in the _StartTime_ property (the Game entity performs the state change.)

**Won and Lost:** It indicates the game is over (it was won or lost.)


#### CellData class:

##### Properties:
* _Type_: It indicates the cell type is: _Mine_, _Empty_ or _Numbe_r. The _Unknown_ type is when the cell hasn't been revealed yet and hence its content remains unknown.
* _IsRevealed_: It indicates whether the cell was revealed (i.e. its content is visible).
* _Mark_: It indicates whether the cell has a mark (_None_, _Flag_ or _Question_).
* _Number_: If the cell is a Number type, then its property contains the number.

##### Methods:
* _Hide()_: It hides the cell. It's transformed to an Unknown type and the value of the Number property is deleted.
* _Reveal()_: The IsRevealed property is set to True.


## Domain view

![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/DomainView.png)

### Description

#### MinesweeperGameFactory class:
It's in charge of building a new game, a new Game instance and its dependencies. At first, the board is created with all cells of type Cell (Class name).

Once the game is created, MinesLocator takes it and places the mines. The MineLocator type to be used comes from the configuration file. There are 2 implementations: 
* _FixedMinesLocator_: It places the mines in fixed locations, determined by their configuration. It's used for testing.
* _RandomMinesLocator_: It places the mines randomly.

When a mine is placed on the board, the Cell is replaced by a MineCell one.

Finally, the Board _setCellNumbers_ private method is invoked, which calculates the numbers that surround the mines. When a cell must contain a number, the cell entity is replaced by a _NumberCell_ one.

#### Game class:

##### Methods
* _GetData()_: It returns to a complete GameData instance with all its updated relationships. 
* _RevealCell()_: It's in charge of revealing the cell by invoking the method _Reveal()_ in the Cell located in the board at the received coordinates. If the cell contained a mine, the game is ended by changing the state to Lost, updating the end time and revealing the location of all the mines. The board is left with Cell or MineCell cells only. If it didn't contain a mine, the state of the game doesn't change.


#### Cell hierarchy classes:
As can be seen, there are 4 types of cells and each of them has a different behavior when executing the _Mark()_ or _Reveal()_ method.

##### Cell Entity Methods:
* _Mark()_: When _IsRevealed_ is _False_, a new _MarkedCell_ cell is created, which refers to the original cell and the one that is on the board and is replaced by this new instance. The original one is assigned to the _MarkedCell _property.
* _Reveal()_: If _IsRevealed_ is _False_, nothing is done. If not, the _IsRevealed _property is updated to _True _and _Reveal()_ is invoked to all the neighbor cells. _False_ is returned, indicating the cell didn't contain any mines.

##### Mine Cell Entity Methods
* _Mark()_: It redirects the invocation to the _Cell_ class _Mark()_ method.
* _Reveal()_: The _IsRevealed_ property is set to _True_ and it returns _True_, indicating a mine was found.

##### Number Cell Methods
* _Mark()_: It redirects the invocation to the _Cell_ class _Mark()_ method.
* _Reveal()_: The IsRevealed property is set to _True_ and it returns _False_, indicating no mine was found.

##### Marked Cell Methods

It represents that the cell has a Flag or Question mark. It implements the Decorator pattern to intercept the _Mark()_ and _Reveal()_ methods.

* _Mark()_: If the parameter’s order is to mark with _Flag_ or _Question_, the mark type is updated and it's ended. If the order is to mark with _None_, the current cell of the board is renewed and replaced by the one in the _MarkedCell_ property, the original one. 
* _Reveal()_: If the cell has the _Flag_ mark, it doesn't do anything and returns _False_. In contrast, if it has the _Question_ mark, first it performs the same process that is carried out in _Mark()_ when the _None_ label is intended and then _Reveal()_ is invoked from the original cell.


## Dal view

![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/DalView.png)

_GameDal_ is in charge of the persistence of games, linking them to a user. There are two implementations, one persists in the memory and the other in a database. The persistence to be used comes from the configuration file.


## Service view

![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/ServiceView.png)


The _IMinesweeperService_ interface defines the methods exposed by the service and there's only one implementation.

All the methods that return _GameData_, except _ShowGame_, hide the data of the cells that aren't revealed. When a cell has the _IsRevealed_ property in _False_, it's transformed to the _Unknown_ type. In this way, clients don't know what's in each of them either. This is information handled by the domain layer only.

The _ShowGame_ method is rather for debugging, returns the original _GameData_ structure with all the information (no _Unknown_ cells).


## Controller view

![](https://github.com/mguerrini/minesweeper-api/blob/main/docs/images/ControllersView.png)

All the X_Request_ entities exist in this layer, the playload received is deserealized into one X_Request_ entity and then transformed to invoke the applicable service method.


