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


![](https://github.com/mguerrini/minesweeper-api/blob/main/docs/images/ControllersView.png)



![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/ServiceView.png)


![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/DomainView.png)




Data access layer

![](https://github.com/mguerrini/minesweeper/blob/main/docs/images/DalView.png)
