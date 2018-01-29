# Class structure
## 1. ProgramManager 
The ****ProgramManager**** class is initialised by the UI. Only 1 instance is created. After that the program manager handles instantiating of the other back-end classed of the API. The _**ProgramManager**_ stores all instances of the back-end classes and they can be accessed through the _**ProgramManager**_ instance

## 2. FoodManager
The **_FoodManager_** class handles deserialization and storing of the **_FoodDef_** dictionary. The **_FoodDef_** dictionary holds all the food items the user can add to their fridge or shopping list. There is only one instance of the _**FoodManager**_ created on program start and it is stored in the _**ProgramManager**_