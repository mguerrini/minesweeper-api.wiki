# Project Structure

There's one package per layer: _controller_, _services_, _domain_, _dal_, _shared_, and _common_. Gin/Gonic is used as a library for the RestAPI server.

This library allows for the interception of the requests before and after they get to the controller. In this way, a kind of AOP (Aspect Oriented Programming) can be implemented. The aspects implemented are executed in the following sequence:

**RecoveryWithWriter** -> **HandleError** -> **HandleRequestAndResponse** -> **Controller**

* _RecoveryWithWriter_: It catches the panics and logs the error and the stack, and returns an Internal Server Error code.

* _HandleError_: If the controller returns an error, this handler catches it and logs the request and the error. It returns an error in a unique format.

* _HandleRequestAndResponse_: If the service execution was correct, it logs the request and the response.


## Package common
There are common component implementations such as Logger, Errors, etc. Two of them are important and widely used: _configs_ and _factory_.

### Package configs
It's in charge of reading config data of one or more files with yaml format. All the application config is in these files.

##### config interface
* _Exist(path string) bool_: It returns _True_ or _False_ indicating if the yaml path exists.
* _IsNil(path string) bool_: It returns _True_ if the path has an associated value. If not, it returns _False_.
* _Clean()_: It cleans the config.
* _GetObject(path string, emptyObj interface{}) error_: It obtains the substructure determined by the path and deserializes it in the object _emptyObj_.
* _GetString(path string) (string, error)_: It returns the string value determined by the path.


## Package factory
It's basically in charge of instantiating a struct with a config name given.
 
`instance, err := factory.GenericFactorySingleton().Create(“root.mineslocator.fixed”)`

It creates an instance determined by the name configuration _“root.mineslocator.fixed”_.


### Requirements to use the component

1. Implement a FactoryMethods
A method in charge of creating an instance that meets the following definition.

`func(configurationName string) (interface{},  error)`

**Where:**
_configurationName (optional, it can be empty):_ Name of the configuration that has to be used to create the instance defined by this Factory. 

2. Register the FactoryMethods. 
This operation has to be performed at the beginning of the tasks since all the factories have to be registered before they are needed. In this solution, this is done within the package _server_.

`factory.FactoryRegistrySingleton().RegisterFactory("random_MinesLocator", domain.CreateRandomMinesLocator)
factory.FactoryRegistrySingleton().RegisterFactory("fixed_MinesLocator", domain.CreateFixedMinesLocator)`

Thenext method register the factory

`RegisterFactory(factoryName string, fact func(configurationName string) (interface{},  error))`

**Where:**
_factoryName_: Name associated to the factory
_fact_: (Method factory) Method that receives a configuration name and returns an entity. Method defined in previous requirement.


3. Define the factory configuration in the yaml configuration file
Within the yaml file, the information needed to use the registered factories and its respective configuration. The configuration yaml structure is as follows:

`
   factoryConfiguracionName: 
      factory: “......”
         configuration:
            ....
            ....
`

**Where**:
_factoryConfigurationName_: Factory configuration root node.
_factory_: It contains the method factory name to be used. This name has to be previously logged. 
Configuration: It contains the configuration expected by the method factory determined in the previous field. 


### Example: create a _MinesLocator_ instance named _fixed1_

#### Configuration file:

`
root:
  mineslocator:
    random:
      factory: "random_MinesLocator"
    fixed1:
      factory: "fixed_MinesLocator"
      configuration:
        mines:
          - "0,0"
          - "0,4"
          - "4,0"
          - "4,4"
          - "2,2"
    fixed2:
      factory: "fixed_MinesLocator"
      configuration:
        mines:
          - "0,0"
          - "1,1"
          - "2,2"
          - "3,3"
          - "4,4"
`

#### Instance creation

 `instance, err := factory.GenericFactorySingleton().Create(“root.mineslocator.fixed1”)`

_Operation:_
* The name of the factory determined by: _“root.mineslocator.fixed1” + “.factory”_ is obtained. In this case, the value returned would be as follows: _fixed_MinesLocator_.
* The method factory associated to _fixed_MinesLocator_ is obtained and it's invoked with the following configuration name as a parameter: _“root.mineslocator.fixed1” + “.configuration”_. 
* The method factory can obtain the configuration of that path in any way, with GetObjet o GetString, etc.


