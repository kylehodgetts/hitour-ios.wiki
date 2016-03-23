# Class Diagram
[![iOS class diagram](http://i.imgur.com/nnigwWz.jpg)](https://camo.githubusercontent.com/f9fae845722ddceca5a7a7708148f990fec7ff83/687474703a2f2f692e696d6775722e636f6d2f6e6e696777577a2e6a7067 "Full screen image")

## Legend
The diagram is split into 3 parts, where each part represents one of application modules: blue, green, and orange.

### Blue section
This part of the diagram represents the models of the application together with their deserialization from json.

### Green section
Here we can see all of the backend logic, such as updating of the local database from server api.

### Orange section
In this section we have both controllers and views for the application, because of how the IOS application are made we are forced to have them in a common section. This section handles all of displaying on the screen.