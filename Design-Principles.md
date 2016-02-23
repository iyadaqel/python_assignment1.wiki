# General comments: 
- Please Commit and push AS SOON AS POSSIBLE. DON'T WAIT UNTIL YOUR CODE IS COMPLETE. 


# HOLA BEBES!! SOME DESIGN PRINCIPLES FOR TODAY
- use camelcase NOT underscore. Example: variableNames, no variable_names
- VARIABLE definitions AT THE Beginning OF THE CLASS


# Software Archt. 

We have been asked to follow Model -> View -> Controller design for our system. 
To read about it: https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller
Some basic concepts: 

- View will just interact with the users and handle their input. 
- The view then will pass everything to the controller where all the magic and logic happens. 
- If the controller needs to get or save any data it will call the models. 
- ALL DATA MUST BE STORED / CREATED in the model classes. 
- A GRAPHICAL USER INTERFACE is an example of a functionality that belongs to the view. 
- Writing to a file is an example of a functionality that belongs to the Model. 
 