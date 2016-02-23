# Security aware programming

This article should serve as guideline how to implement functionality with user restricted access, in particular how to set up secured database entities and functionality to execute CRUD methods via a secured REST api. 

## OwnedResource

FREME provides a framework to provide access control to any kind of database entity. A database entity using the FREME access control is an `OwnedResource`. Using this framework you can implement easily the following security rules:
* A database field `visibility` which can be set to `PRIVATE` or `PUBLIC` controls the access control. Further, every OwnedResource has a database field `owner` which points to the user that has created the entity.
* Everyone has read access to `PUBLIC` entities but only the owner has write (update / delete) access.
* Only the owner can read, update or delete `PRIVATE` entities.

See also [knowledge-base authentication article](http://api-dev.freme-project.eu/doc/knowledge-base/authentication.html) to have an overview about FREME authentication.

FREMECommon provides the entity superclass `OwnedResource` which can be used to ease the implementation of [Spring Data JPA](http://projects.spring.io/spring-data-jpa/) based entities hold by a certain FREME user. 
A full implementation of restricted database entities has to contain implementations of the classes:

* OwnedResource: define the entity model
* OwnedResourceRepository: define the interface to the database
* OwnedResourceDAO: define CRUD operations

Check out the [freme-examples git repository](https://github.com/freme-project/freme-examples), it contains the module [diary](https://github.com/freme-project/freme-examples/tree/master/diary) which provides two well documented working examples of implemented OwnedResources.

Have a look at the [Spring Security Reference Documentation](https://docs.spring.io/spring-security/site/docs/3.0.x/reference/springsecurity.html) if you want to dive deeper into the topic.
   
   
### OwnedResource model

Entities inheriting from OwnedResource contain the following fields:

 * `id`: an auto incremented id
 * `creationTime`: a timestamp holding the creation time of the entity object
 * `owner`: the user object which owns the entity object
 * `visibility`: defines the accessibility for FREME users other than the owner. Could be `PRIVATE` (no access) or `PUBLIC` (read access, this is the default).
 * `description`: a short description
 
Furthermore they have to implement the java interface `Serializable`.

A simple entity model class could look like this:

```
// Ensure to use this package, otherwise your entities are not integrated into the database schema!
package eu.freme.common.persistence.model

//// if you want to do some manual (de)serialization of complex objects, uncomment this
// import com.fasterxml.jackson.annotation.JsonIgnore;
// import com.fasterxml.jackson.core.JsonProcessingException;
// import com.fasterxml.jackson.databind.ObjectMapper;
// import com.fasterxml.jackson.databind.ObjectWriter;
// import com.fasterxml.jackson.databind.type.TypeFactory;

@Entity
//// uncomment this to set a specific table name
// @Table(name = "TABLE_NAME")
public class SimpleEntity extends OwnedResource {
    
    //// see description below (Using complex objects)
    // @JsonIgnore 
    @Lob
    String someData;

    public SimpleEntity(){super();}
   
    public String getSomeData(){
       return someData;
    }
    
    public void setSomeData(String newData){
        this.someData = newData;
    }
    
    //// uncomment this if you want to use 'name' as object identifier instead of the 'id' field
    // String name;
    //
    // @JsonIgnore
    // @Override
    // public String getIdentifier(){
    //    return getName();
    // }
    //
    // public String getName(){
    //    return name;
    // }
    //    
    // public void setName(String newName){
    //    this.name = newName;
    // }   
    
    //// Using complex objects
    //// If you want to use complex objects 
    //// with manual (de)serialization,
    //// add @JsonIgnore to the serialized data to avoid 
    //// replication in the produced json.
    // @Transient // do not persist this to the database
    // List<OtherClass> deserializedData;
    //
    //// Furthermore, overwrite the following methods:
    //// This is executed after the entity was created from the database content
    // @Override
    // public void postFetch(){
    //   // do deserialization via Jackson
    //   try{
    //       ObjectMapper mapper = new ObjectMapper();
    //       deserializedData = mapper.readValue(someData,
    //               TypeFactory.defaultInstance().constructCollectionType(List.class, OtherClass.class));
    //   } catch (IOException e) {
    //       throw new InternalServerErrorException("Could not deserialize data.");
    //   }
    // }
    // 
    //// This is executed before the entity will be persisted to the database
    // @Override
    // public void preSave(){     
    //   // do serialization via Jackson
    //   try {
    //      ObjectWriter ow = new ObjectMapper().writer().withDefaultPrettyPrinter();
    //      someData = ow.writeValueAsString(deserializedData);
    //    } catch (JsonProcessingException e) {
    //        throw new BadRequestException("Could not serialize data.");
    //    }
    // }
    //
    //// And define the getter/setter to access the deserialized data directly:
    // 
    // public List<OtherClass> getDeserializedData(){ 
    //    return deserializedData;
    // }
    // 
    // public void setDeserializedData(List<OtherClass> newData){
    //    this.deserializedData = newData;
    // }
}
```

### OwnedResourceRepository

To enable the database interface via [Spring Data JPA](http://projects.spring.io/spring-data-jpa/) you can implement a class inheriting from `OwnedResourceRepository`. By default, just a getter for entities via the `id` field is initialized. If this satisfies your needs, let the class empty:

```
// Ensure to use this package, otherwise the repository interface will not be scanned by Spring!
package eu.freme.common.persistence.repository;

import eu.freme.common.persistence.model.SimpleEntity;

public interface SimpleEntityRepository extends OwnedResourceRepository<SimpleEntity> {
  //// uncomment this if you want to use 'name' as object identifier instead of the 'id' field
  // SimpleEntity findOneByName(String name);
}
```

### OwnedResource Data Access Object (OwnedResourceDAO)

CRUD operations should be performed via DAO objects inheriting from `OwnedResourceDAO`.  

Children of `OwnedResourceDAO` provide the following functionality:

 * `findOneByIdentifier(String identifier)`
 * `save(Entity entity)`
 * `delete(Entity entity)`
 * `updateOwner(Entity entity, User newOwner)`
 
All these methods ensure the needed access rights, that is read access for `findOneByIdentifier` and read and write access for the other methods. An `AccessDeniedException` is thrown if the access is permitted.  

To enable default access restrictions just implement the abstract method `tableName()` according to your entity model class. By default, if you have not especially defined a table name via the `@Table` annotation, this should look like:
 
```
// Ensure to use this package, otherwise the repository interface will not be scanned by Spring!
package eu.freme.common.persistence.dao;

import eu.freme.common.persistence.model.SimpleEntity;
import eu.freme.common.persistence.repository.SimpleEntityRepository;
import org.springframework.stereotype.Component;

@Component
public class SimpleEntityDAO extends OwnedResourceDAO<SimpleEntity> {

public String tableName() {
   //// unless you have not set a specific table name in the model class 
   //// via the @Table(name = "TABLE_NAME") annotation
   return SimpleEntity.class.getSimpleName(); 
}
```
 
If you have the need for a specific identifier other than the auto incremented `id`, you have to overwrite the method `findOneByIdentifierUnsecured`. The following code uses the field `name` as entity identifier:
 
```
@Override
public SimpleEntity findOneByIdentifierUnsecured(String identifier){
   return ((SimpleEntityRepository)repository).findOneByName(identifier);
}
```

Classes inheriting from OwnedResourceDAO also can check the read and write access for an entity directly by calling
`checkReadAccess(Entity entity)` and `checkWriteAccess(Entity entity)`.


## REST controller

If you have implemented the classes above, it is very easy to set up a REST controller to manipulate your entities in a restricted manner. That is, the user credentials encoded in the token send as HTTP header `X-Auth-Token` are used to decide if the current request is permitted.

FREMECommon provides the abstract class `OwnedResourceManagingController`, which enables the following endpoints:

 * `POST /manage`: add an entity and return the created entity serialized as JSON
 * `GET /manage`: request all entities, which are accessible, serialized as JSON
 * `GET /manage/{identifier}`: request a certain entity, serialized as JSON 
 * `PUT /manage/{identifier}`: update a certain entity and return the updated entity serialized as JSON
 * `DELETE /manage/{identifier}`: delete a certain entity

To get this functionality, you have to create a class inheriting from `OwnedResourceManagingController<Entity>` and implement at least these methods:

 * `Entity createEntity(String body, Map<String, String> parameters, Map<String, String> headers) throws BadRequestException`
 * `void updateEntity(Entity entity, String body, Map<String, String> parameters, Map<String, String> headers) throws BadRequestException`

`createEntity` will be executed when calling `POST /manage`, `updateEntity` when calling `PUT /manage/{identifier}`.
These methods do not have to handle the modification of `owner` or `visibility`, these fields are set/updated after these methods. To change these properties, the query parameters:

 * `visibility` and
 * `newOwner` (only via `PUT /manage/{identifier}`)
 
are used. So it is possible to ensure the state of these properties while testing.

Exceptions like `org.springframework.security.access.AccessDeniedException`, `eu.freme.common.exception.BadRequestException`, `org.json.JSONException` and `eu.freme.common.exception.FREMEHttpException` are caught in the methods they can occur in and forwarded as HTTP error responses.  

The following code provides the HTTP endpoints (like described above):

 * `POST /mysandbox/manage`
 * `GET /mysandbox/manage`
 * `GET /mysandbox/manage/{identifier}`
 * `PUT /mysandbox/manage/{identifier}`
 * `DELETE /mysandbox/manage/{identifier}`

```

import eu.freme.common.exception.BadRequestException;
import eu.freme.common.persistence.model.SimpleEntity;
import eu.freme.common.rest.OwnedResourceManagingController;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;


import java.util.Map;

@RestController
@RequestMapping("/mysandbox")
public class SimpleEntityController extends OwnedResourceManagingController<SimpleEntity> {
    @Override
    protected SimpleEntity createEntity(String body, Map<String, String> parameters, Map<String, String> headers) throws BadRequestException {
        //// implement body/parameter validation here
        SimpleEntity newEntity = new SimpleEntity();
        newEntity.setSomeData(body); 
        return newEntity;       
    }

    @Override
    protected void updateEntity(SimpleEntity simpleEntity, String body, Map<String, String> parameters, Map<String, String> headers) throws BadRequestException {
        //// implement body/parameter validation here
        simpleEntity.setSomeData(body);
    }
}

```


## Test the REST controller

// TODO: fix/explain the following!

The class `OwnedResourceManagingHelper` in the package `eu.freme.bservices.testhelper` contains functionality to ease testing of the CRUD methods.


```
public class SimpleEntityControllerTest {
    private Logger logger = Logger.getLogger(SimpleEntityControllerTest.class);
    private AuthenticatedTestHelper ath;
    private OwnedResourceManagingHelper<SimpleEntity> ormh;
    final static String serviceUrl = "/mysandbox";

    public SparqlConverterControllerTest() throws  UnirestException {
        ApplicationContext context = IntegrationTestSetup.getContext("simple-entity-controller-test-package.xml");
        ath = context.getBean(AuthenticatedTestHelper.class);
        ormh = new OwnedResourceManagingHelper<>(serviceUrl,SimpleEntity.class, ath, null);
        ath.authenticateUsers();
    }

    @Test
    public void testSimpleEntityManagement() throws UnirestException, IOException {
        SimpleEntityRequest request = new SimpleEntityRequest("data1");
        SimpleEntityRequest updateRequest = new SimpleEntityRequest("data2");
        ormh.checkCRUDOperations(request, updateRequest);
    }
}

```