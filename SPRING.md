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