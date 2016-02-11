This tutorial explains how to implement a new e-Service in FREME. A FREME e-Service is an enrichment service for Natural Language Processing exposed via a REST API and that follows the NIF API specifications. You can find the full source code of the tutorial in the e-capitalization project in the [freme-examples] GitHub repository.

# Explanation of the e-Service

This e-Service is called e-Capitalization. It enriches text with a capitalized version of it. Like all FREME e-Services it takes NIF or plaintext as input. Example for NIF input is

```
@prefix nif:<http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
@prefix itsrdf: <http://www.w3.org/2005/11/its/rdf#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
<http://example.org/document/1#char=0,21>
  a nif:String , nif:Context, nif:RFC5147String ;
  nif:isString "Welcome to Berlin"^^xsd:string;
  nif:beginIndex "0"^^xsd:nonNegativeInteger;
  nif:endIndex "21"^^xsd:nonNegativeInteger;
  nif:sourceUrl <http://differentday.blogspot.com/2007_01_01_archive.html>.
```

An example CURL request to the e-Service is

```
curl -X POST "http://localhost:8080/e-capitalize?input=hello+world&informat=text"
```

The output of above example is

```
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
@prefix nif:   <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .

<http://freme-project.eu/#char=0,11>
        a               nif:RFC5147String , nif:Context , nif:String ;
        <http://freme-project.eu/capitalize>
                "HELLO WORLD"^^xsd:string ;
        nif:beginIndex  "0"^^xsd:nonNegativeInteger ;
        nif:endIndex    "11"^^xsd:nonNegativeInteger ;
        nif:isString    "hello world" .
```

# File / folder structure

The example project consists of 5 files:

* [ECapitalizationService.java](https://github.com/freme-project/freme-examples/blob/master/e-capitalization/src/main/java/eu/freme/eservices/example/ECapitalizationService.java) contains the business logic of the e-Service. Here it creates a REST endpoint and performs the enrichment.
* [ECapitalizationServiceTest.java](https://github.com/freme-project/freme-examples/blob/master/e-capitalization/src/test/java/eu/freme/eservices/example/ECapitalizationServiceTest.java) is a unit test for ECapitalizationService.
* [pom.xml](https://github.com/freme-project/freme-examples/blob/master/e-capitalization/pom.xml) is the maven configuration file of the project.
* [e-capitalization.xml](https://github.com/freme-project/freme-examples/blob/master/e-capitalization/src/main/resources/spring-configurations/e-capitalization.xml) is the spring configuration file that needs to be imported in order to add the e-Capitalization service to a FREME package.
* [e-capitalization-test-package.xml](https://github.com/freme-project/freme-examples/blob/master/e-capitalization/src/test/resources/e-capitalization-test-package.xml) is a FREME package that starts only e-Capitalization service for the unit tests.