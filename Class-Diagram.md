# Class Diagram
![iOS class diagram](http://i.imgur.com/nnigwWz.jpg)

## Legend
The diagram is split into 3 parts, where each part represents one of application modules: blue, green, and orange.

### Blue section
This part of the diagram represents the models of the application together with their deserialization from json.

### Green section
Here we can see all of the backend logic, such as updating of the local database from server api.

### Orange section
In this section we have both controllers and views for the application, because of how the IOS application are made we are forced to have them in a common section. This section handles all of displaying on the screen.