# Design goals

The FREME architecture provides a framework to create natural language processing applications that

* expose their services through REST APIs.
* use the Natural Language Interchange Format (NIF) as input / output format.
* are implemented in Java.

The framework was designed to fulfill these goals:

* Decoupling and high modularity of its components
* Reusability of the components
* Easy integration of new services through re-use of components.

# Elements of the architecture

This image shows the three layer architecture of FREME:

https://github.com/freme-project/Documentation/blob/master/img/freme-architecture.PNG)

The basic services form the bottom layer. There is FREMECommon which provides common codes that form the basis of all FREME applications. Examples for their functionality are

* Provide a common persistence layer
* Provide helper functions to read and write NIF
* Provide helper functions to start a web server and REST endpoints

In the bottom layer next to FREMECommon are the optional basic services. These basic services provide functionality that are useful for such applications. They can be optionally included in any application that uses FREME. Example of basic services are

* e-Internationalization service that offers additional input and output formats for FREME.
* CORS service that enables Cross Origin Resource Sharing on the API endpoints.
* Rate Limiter that allows to control the amount of API calls each user can perform.

# Technical details