# **Preface**
In this example I would share techniques used for a project at work. I had to realize a VB.net windows form application storing data in an Oracle server. I can’t use entity framework or other recent developing techniques, so I realize manually an entity data model and context trying to maximize code reusing. 
At the same time i tried to use jSon query to retrieve data from database.  
For this example i realized a c# windows form application managing a veterinary surgery. It registers information for customers, animals owned by customers, animal type, treatment done to animals and treatment type.

## [**Database**](https://github.com/cervelliriccardo/VetenaryExample/wiki/Database)
Realizing this demo i discover that next SQL Server 2016 version will have native support for jSon query, so i decided to use this evaluating version to design my db.  
In the Database page there is description of techniques i applied for database.
[DataBase](https://github.com/cervelliriccardo/VetenaryExample/wiki/Database)

## [**Entity data model**](https://github.com/cervelliriccardo/VetenaryExample/wiki/Entity-data-model)  
Entity data model implements IEditableObject to manage transaction and datasource objects (backup data before edit and then commit or rollback the change). Implements ICloneable to give clone functionality and IEquatable to give compare capabilities. It implements IBaseEntity for have access to common fields and functionality for all the entity in the model.  
In the Entity page there is description of techniques i applied.
[Entity data model](https://github.com/cervelliriccardo/VetenaryExample/wiki/Entity-data-model)

## [**Data access layer**](https://github.com/cervelliriccardo/VetenaryExample/wiki/Data-access-layer)  
This is the library used to connect to database and read and write data.  
To save code writing i realized a mechanism to add parameters at put data commands by using the base class function and an enumerator to select which fields we want to send to db.  
In the Data access layer page there is description of techniques i applied. [Data access layer](https://github.com/cervelliriccardo/VetenaryExample/wiki/Data-access-layer)  
## [**Application forms**](https://github.com/cervelliriccardo/VetenaryExample/wiki/Application-forms)
The application is a Windows form type. It is a simple crud application so, many forms have design and functionality in common. I created two kind of base forms, one for the simplest module that manage single table data, and another for the forms that show a list of main entity and manage the detail for these entities and for related ones.  
In the Application forms page there is description of techniques i applied. [Application forms](https://github.com/cervelliriccardo/VetenaryExample/wiki/Application-forms)  
