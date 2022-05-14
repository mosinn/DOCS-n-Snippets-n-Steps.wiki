# Logging info detailed - AUTO-CONFIGURATION-REPORT 
- logging.level.org.springframework = debug 
- Look for "AUTO-CONFIGURATION-REPORT" in logs for ALL things spring has kept ready like request mappers, filters, interceptors,message converters etc

# MVC REST quick
- @RestController
- @RequestBody
- @ResponseBody
- @GetMapping
- @PostMapping
- @PathVariable
- @Service


# Jackson write date as Human readable when in bean
- spring.jackson.serialization.write-dates-as-timestamps=false

# POST should return 201 not 200 ie 201 CREATED http status. Also as per rest good practice should return URI of created resource using:
- inside Controller > URI uri = ServletUriComponentsBuilder.fromCurrentRequest.path("{id}").buildAndExpand(newUser.getId()).toUri()
- return ResponseEntity.created(uri).build();

# MVC - CUSTOM EXCEPTION STRUCTURE, instead of default structure from Spring ? @ResponseStatus on EXCEPTION class NOT ENOUGH? 
- https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud/learn/lecture/8005638#overview
- Extend <ResponseEntityExceptionHandler> abstract class from Spring 
- Annotate to tell Spring it applies to ALL CONTROLLERS - @ControllerAdvice
- Add @RestController as well
- Copy then <@Override no :) > handle<CUSTOM>Exception() impl along with its starting @ExceptionHandler annotation...
- @ExceptionHandler annotation is key here, method is not overridden and can be custom name
- FILTERS how to do ?

# VALIDATION
- https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud/learn/lecture/8005648#overview
- Use @Valid near @RequestBody
- Add @NotNull etc in RequestBody representing Bean, and add messages as well 
- We can change response structure in same way as above, and use ex.getBindingResult to change response details.
- Here difference is we @Override handleMethodArgumentNotValid()
- We get details to be set into custom exception pojo, using ex.getBindingResult()
- Impl lib is hibernate-validator~jar
- Maven changes not needed as already part of spring-boot-web-starter
-

# HATEOS
- https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud/learn/lecture/8005652#overview
- ControllerLinkBuilder.* static
- Instead of normal response, we return wrapped response. Wrapper is [Resource<RealObject>]
- After building real object from service, we decorate the wrapper code using above static import and inject that there and return.
- Wrapper<ActualReturnType> + wrapper.add(linkTo.withRel() where linkTo = Resource.linkTo(methodOn(this.getClass()).someLocalMappedMethod())
- In summary, HATEOS spits out a wrapped initial response, with _links{} add-on, of OTHER MAPPED controller method's POSTMAN URL


# AUTHENTICATION and AUTHORISATION
- https://www.baeldung.com/spring-security-method-security
- https://www.youtube.com/watch?v=i21h6ThUiWc
- https://www.youtube.com/watch?v=AQ-JMjPoPIc
- https://www.youtube.com/watch?v=TNt3GHuayXs
- https://www.youtube.com/watch?v=X80nJ5T7YpE
- https://www.youtube.com/watch?v=iyXne7dIn7U
- https://www.youtube.com/watch?v=payxWrmF_0k

# Load custom non application YML properties as ready made objects eg Maps with @PropertyResource and custom bean
- https://docs.spring.io/spring-boot/docs/1.2.5.RELEASE/reference/html/boot-features-external-config.html
- https://www.baeldung.com/spring-yaml-propertysource
- https://www.baeldung.com/spring-yaml-inject-map
- When the @EnableConfigurationProperties annotation is applied to your @Configuration, any beans annotated with @ConfigurationProperties will be automatically configured from the Environment properties. 

# @DependsOn , @Primary @Order and control bean dependency initialization order if that needs to be controlled
- https://www.baeldung.com/circular-dependencies-in-spring gives details

# SPRING JWT method SECURITY
- https://www.baeldung.com/spring-security-create-new-custom-security-expression