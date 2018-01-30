## 1. ProgramManager 
The _**ProgramManager **_class is initialised by the UI. Only 1 instance is created. After that the program manager handles instantiating of the other back-end classed of the API. The _**ProgramManager**_ stores all instances of the back-end classes and they can be accessed through the _**ProgramManager**_ instance

## 2. FoodManager
The **_FoodManager_** class handles deserialization and storing of the **_FoodDef_** dictionary. The **_FoodDef_** dictionary holds all the food items the user can add to their fridge or shopping list. There is only one instance of the _**FoodManager**_ created on program start and it is stored in the _**ProgramManager**_

## 3. RecipeManager
The _**RecipeManager **_class handles deserialization of the dictionary of recipes in the RecipeSaves file. It also handles sorting recipes based on the users preferences, type of recipe, what recipes the user has the ingredients for and what recipes are for breakfast, lunch and dinner. 

## 4. FoodManager
The **_FoodManager _**class handles deserialization of the dictionary of recipes in the FoodData file. It handles storing the recipes in a dictionary that can be accesed by _**ProgramManager **_> _**FoodManag **_> _Foods_. The instance of the class is created an stored in the _**ProgramManager**_.
