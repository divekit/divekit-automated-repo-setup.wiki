# Individualization

If you want your project to be randomized slightly use the configuration files *variationsConfig.json*, *variableExtensionsConfig* and *relationsConfig* to create variables. Variables can be referenced later by their name encapsulated in configured signs. e.g.: $ThisIsAVariable$. 

## Variable Generation

There are three types of variables:

### Object Variables

 *Object Variables* are used to randomize Entities and Value Objects. Such variables are created by defining one or multiple ids and an array of possible object variations. Object variations can contain attributes which will later be transformed into a variable. An example attribute could be *Class* which contains the class name of an entity. Keep in mind that attributes can not only be limited to a single primitive value but can only be expressed as a new object inside the json. The following json shows a possible declaration of two object variations inside the *variationsConfig*:

 ```json
{
    "ids": "Vehicle",
    "objectVariations": [
        {
            "id": "Car",
            "Class": "Car",
            "RepoClass": "CarRepository",
            "SetToOne": "setCar",
            "SetToMany": "setCars"
        },  
        {
            "id": "Truck",
            "Class": "Truck",
            "RepoClass": "TruckRepository",
            "SetToOne": "setTruck",
            "SetToMany": "setTrucks"
        },  
        {
            "id": "Train",
            "Class": "Train",
            "RepoClass": "TrainRepository",
            "SetToOne": "setTrain",
            "SetToMany": "setTrains"
        }
    ],
    "variableExtensions": [ "Getter" ]
},
{
    "ids": ["Wheel1", "Wheel2"],
    "objectVariations": [
        {
            "id": "FrontWheel",
            "Class": "FrontWheel",
            "RepoClass": "FrontWheelRepository",
            "SetToOne": "setFrontWheel",
            "SetToMany": "setFrontWheels"
        },
        {
            "id": "BackWheel",
            "Class": "BackWheel",
            "RepoClass": "BackWheelRepository",
            "SetToOne": "setBackWheel",
            "SetToMany": "setBackWheels"
        }
    ],
    "variableExtensions": [ "Getter" ]
}
 ```

 The defined object variations are now randomly assigned to the variables *Vehicle*, *Wheel1* and *Wheel2*. The following dictionary shows variables which result from above declaration:

 ```
VehicleClass: 'Truck',
VehicleRepoClass: 'TruckRepository',
VehicleGetToOne: 'getTruck',
VehicleGetToMany: 'getTrucks',
VehicleSetToOne: 'setTruck',
VehicleSetToMany: 'setTrucks',
Wheel1Class: 'Backwheel',
Wheel1RepoClass: 'BackwheelRepository',
Wheel1GetToOne: 'getBackWheel',
Wheel1GetToMany: 'getBackWheels',
Wheel1SetToOne: 'setBackWheel',
Wheel1SetToMany: 'setBackWheels',
Wheel2Class: 'FrontWheel',
Wheel2RepoClass: 'FrontWheelRepository',
Wheel2GetToOne: 'getFrontWheel',
Wheel2GetToMany: 'getFrontWheels',
Wheel2SetToOne: 'setFrontWheel',
Wheel2SetToMany: 'setFrontWheels'
 ```

 In the example above you can see that some variables could be derived from already existing variables. The *setter* variables are a perfect example for this. Such variables can also be defined through variable extensions. This is done for the *getter* variables in the example. Two steps are required to define such derived variables:

 1. Define a rule for a variable extension in the config *variableExtensionsConfig.json*:

 ```json
{
    "id": "Getter",
    "variableExtensions": 
    {
        "GetToOne": 
        {
            "preValue": "get",
            "value": "CLASS",
            "postValue": "",
            "modifier": "NONE"
        }, 
        "GetToMany": 
        {
            "preValue": "get",
            "value": "PLURAL",
            "postValue": "",
            "modifier": "NONE"
        }
    }   
}
 ```
 
 The *value* attribute references an already existing variable which is modified through the given *modifier*. Valid modifiers can for example convert the given variable to an all lower case variant.

 The resulting value is then concatenated with the *preValue* and *postValue* like so: preValue + modifier(value) + postValue. 

 2. Define a certain variable extension for an object by adding the id of the variable extension to the list of variable extensions of an object (see example above).
 
 ### Relation Variables

 *Relation Variables* are used to randomize relations between entities. They are defined by declaring an array of *relationships* and an array of *relationObjects* inside the *variationsConfig*. Both arrays must be of equal length because each set of relationObjects will be assigned to an relationShip.

 In order to define a relationShip you have to provide an id and a reference to an relationShip type. These types are defined in the file *relationsConfig* and can contain any kind of attributes:

 ```json
{
    "id": "OneToOne",
    "Umlet": "lt=-\nm1=1\nm2=1",
    "Short": "1 - 1",
    "Description": "one to one"
}
 ```

 In order to define a set of relationObjects you have to provide an id and two object references. The following json shows an example definition for relations:

 ```json
{
    "relationShips": [
        {
            "id": "Rel1",
            "relationType": "OneToOne"
        }, {
            "id": "Rel2",
            "relationType": "OneToMany"
        }
    ],
    "relationObjects": [
        {
            "id": "RelVehicleWheel1",
            "Obj1": "Vehicle",
            "Obj2": "Wheel1"
        }, {
            "id": "RelVehicleWheel2",
            "Obj1": "Vehicle",
            "Obj2": "Wheel2"
        }
    ]
}
 ```

For each relationship two kind of variables will be generated. 

- One kind of variable will clarify which objects belong to a certain relationship. These variables will start with for example *Rel1* as defined in the section *relationShips*.

- Another kind of variable will clarify which relationship belongs to a set of objects. These variables will start with for example *RelVehicleWheel1* as defined in the section *relationObjects*.

For each of these two kinds a set of variables will be gernated. The first set contains attributes of the relation types defined in the *relationsConfig*. The other set contains attributes of the objects defined in the *variationsConfig*.

The following json shows a set of variables which will be generated for a single relationship:

```
Rel1_Umlet: 'lt=-\nm1=1\nm2=1',
Rel1_Short: '1 - 1',
Rel1_Description: 'one to one',
Rel1_Obj1Class: 'Truck',
Rel1_Obj1RepoClass: 'TruckRepository',
Rel1_Obj1GetToOne: 'getTruck',
Rel1_Obj1GetToMany: 'getTrucks',
Rel1_Obj1SetToOne: 'setTruck',
Rel1_Obj1SetToMany: 'setTrucks',
Rel1_Obj2Class: 'Backwheel',
Rel1_Obj2RepoClass: 'BackwheelRepository',
Rel1_Obj2GetToOne: 'getBackWheel',
Rel1_Obj2GetToMany: 'getBackWheels',
Rel1_Obj2SetToOne: 'setBackWheel',
Rel1_Obj2SetToMany: 'setBackWheels',

RelVehicleWheel1_Umlet: 'lt=-\nm1=1\nm2=1',
RelVehicleWheel1_Short: '1 - 1',
RelVehicleWheel1_Description: 'one to one',
RelVehicleWheel1_Obj1Class: 'Truck',
RelVehicleWheel1_Obj1RepoClass: 'TruckRepository',
RelVehicleWheel1_Obj1GetToOne: 'getTruck',
RelVehicleWheel1_Obj1GetToMany: 'getTrucks',
RelVehicleWheel1_Obj1SetToOne: 'setTruck',
RelVehicleWheel1_Obj1SetToMany: 'setTrucks',
RelVehicleWheel1_Obj2Class: 'Backwheel',
RelVehicleWheel1_Obj2RepoClass: 'BackwheelRepository',
RelVehicleWheel1_Obj2GetToOne: 'getBackWheel',
RelVehicleWheel1_Obj2GetToMany: 'getBackWheels',
RelVehicleWheel1_Obj2SetToOne: 'setBackWheel',
RelVehicleWheel1_Obj2SetToMany: 'setBackWheels',
```

### Logic variables

*Logic Variables* are used to randomize logic elements of an exercise. The idea behind this concept is that you can define multiple groups of business logic, but only one group of business logic is assigned to each individual exercise. Logic variables can also be used to define text which decribes a certain business logic. Here is an example for the definition of logic variables:

```json
{
    "id": "VehicleLogic",
    "logicVariations": [
        {
            "id": "VehicleCrash",
            "Description": "Keep in mind that this text is just an example. \nThis is a new line" 
        },
        {
            "id": "VehicleShop",
            "Description": "The Vehicle Shop exercise was selected" 
        }
    ]
}
```

Above example will generate only one variable which is called *VehicleLogicDescription*. The interesting part of the logic variations are the *ids*. If you add an *underscore* followed by such an *id* to the end of a file this file is only inserted into an individual repository if the said id was selected during the randomization. 

e.g.: The file VehicleCrashTest_VehicleCrash.java is only inserted if the logic *VehicleCrash* was selected. The file VehicleShopTest_VehicleShop.java is only inserted if the logic *VehicleShop* was selected.

This can be used to dynamically insert certain test classes which test a specific business logic. If a certain test class was not inserted to an individual repository the one who solves this exercise does not have to implement the corresponding business logic.

## Variable Post Processing

Often variable values are needed not only in capital letters but also in lower case format. Therefore for each generated variable there will be three different types generated:

1. The first type is the variable itselt without further changes e.g.: VehicleClass -> MonsterTruck

2. The second type sets the first char to lower case e.g.: vehicleClass -> monsterTruck

3. The third type sets all chars to lower case e.g.: vehicleclass -> monstertruck

## Variable Replacement

In the process of repository individualization all defined variables will be replaced in all the origin repository files with their corresponding value. Typically every variable which should be replaced is decorated with a specific string at the start and the end of the variable e.g: $VehicleClass$ or xxxVehicleClassxxx. This string helps identifying variables. If needed this string can be set to an empty string. In this case the variable name can be inserted in specific files without futher decoration. This can lead to problems in terms of variable replacement so that the Divekit will take certain measures to ensure that all variables are replaced correctly. This decoration string can be configured in the *originRepositoryConfig*:

```json
{
    "variables": {
        "variableDelimeter": "$"
    }
}
```

## Variable Value Warnings

If this feature is activated within the *repositoryConfig* the tool will spit out warnings which will inform you if there are suspicious variable values remaining after variable placeholders have been replaced. If for example a learner has to solve an exercise which contains Trucks instead of Cars (see config above) then the solution of this leaner should not contain variable values like "Car", "CarRepository", "setCar" or "setCars". In the *originRepositoryConfig* you can define a whitelist of file types which should be included in the warning process. Additionally an ignoreList can be configured. If a variable value is contained in one of the defined values inside the ignoreList this specific variable value will not trigger a warning. The following json is an example for the discussed configurable options:

```json
{
    "warnings": {
        "variableValueWarnings": {
            "typeWhiteList": [
                "json",
                "java",
                "md"
            ],
            "ignoreList": [
                "name",
                "type"
            ]
        }
    }
}
```

## Individual Repository Persist

If you run the tool the default behaviour is that it will generate individual variables for each repository which is specified in the *repositoryConfig*. If you want to reuse already generated variables you can set "useSavedIndividualRepositories" to "true" and define a file name under "savedIndividualRepositoriesFileName". The file name is relative to the folder "resources/individual_repositories". These options are defined in the *repositoryConfig*:

```json
{
    "individualRepositoryPersist": {
        "useSavedIndividualRepositories": true,
        "savedIndividualRepositoriesFileName": "individual_repositories_22-06-2021 12-58-31.json"
    }
}
```

A single entry in such an individual repositories file can be edited with a normal text editor and could look like this:


```json
{
    "id": "67e6be38-ae36-4fbf-9d03-0993d97f7559",
    "members": [
        "user1"   
    ],
    "individualSelectionCollection": {
        "individualObjectSelection": {
            "Vehicle": "Truck",
            "Wheel1": "BackWheel",
            "Wheel1": "FrontWheel"
        },
        "individualRelationSelection": {
            "Rel1": "RelVehicleWheel2",
            "Rel2": "RelVehicleWheel1"
        },
        "individualLogicSelection": {
            "VehicleLogic": "VehicleCrash"
        }
    }
}
```

