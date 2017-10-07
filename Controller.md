The Controller class is an abstract class and contains a couple of usefull functions that could always be used by a controller. Of course in order to use this you must extend the Controller class in your initial controller.

# properties

 - Stage primaryStage
 * HashMap<String, Object> mainProps

# functions

## initStage
This function is basicly the constructor of the Controller class. It makes the class stage aware and can be given properties that you may want to move along with te Controllers.

### parameters:

**javafx.stage.Stage stage**

This gives the Stage so the controller is stage aware and can change any property of the stage.

**java.util.HashMap HashMap<String,Object> globalProps** (optional)

This gives you the ability to pass any object along with the stage.

## nextScene

sets the Stage to the next scene and makes sure that the 

### parameters

**String location**

insert a path relative to the path of another Controller to get to that scene

