# About
The aim of this section is to explain the way the application has been laid out and is being developed. The front-end follows a Model, View, View Model architectural style and interacts with a server and back-end whether data is stored. Apart from the initial application load, the intention is for http/json data to go from the client to the server. See diagram below:
![MVVM full-stack app configuration](https://js.devexpress.com/Content/images/doc/17_1/PhoneJS/scheme-app-structure.png)

## Primary Objects & Associated Methods
The primary objects of this application are:
1. Design 
2. Organisation
3. User

Their associated methods, i.e methods that change their fields in certain ways are going to be stored on corresponding services within the client model, rather than on the server. The reason for this choice is so that the data transferred between client and server is strictly key-value pairs rather than key-value pairs and methods.