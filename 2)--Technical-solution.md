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

**Playing:** It indicates the game started but isn't over yet. In the Created state, when some action is performed on the board, it changes to the Playing state and the start time is set in the StartTime property (the Game entity performs the state change.)

**Won and Lost:** It indicates the game is over (it was won or lost.)


#### CellData class:

##### Properties:
* Type: It indicates the cell type is: Mine, Empty or Number. The Unknown type is when the cell hasn't been revealed yet and hence its content remains unknown.
* IsRevealed: It indicates whether the cell was revealed (i.e. its content is visible.)
* Mark: It indicates whether the cell has a mark (None, Flag or Question.)
* Number: If the cell is a Number type, then its property contains the number.

##### Methods:
* Hide(): It hides the cell. It's transformed to an Unknown type and the value of the Number property is deleted.
* Reveal(): The IsRevealed property is set to True.


## Domain view

![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/DomainView.png)




![](https://github.com/mguerrini/minesweeper-api/blob/main/docs/images/ControllersView.png)



![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/ServiceView.png)






Data access layer

![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/DalView.png)
