### If we expect method under test  will throw and exception
 @Test(expected = NameNotFoundException.class)

###Mockito Wiki:
[https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)

### CHAINED METHODS testing
- @Mock(answer = Answers.RETURNS_DEEP_STUBS)
- USeful for builder pattern, however, verification of only last method in chain is possible.
- traditional way is individual  stubbing
- https://www.baeldung.com/mockito-fluent-apis

### MVC
## Spring Boot CONTROLLER jUnit4
Controller must be tested using 
* @RunWith(SpringRunner.class)
* @SpringBootTest
* @AutoConfigureMockMvc
* ...class...
* @Autowire MockMvc mockMvc

# DONT Mock everything eg POJOS, instead fill and use
- https://www.baeldung.com/java-faker
- http://mtedone.github.io/podam/
- https://github.com/j-easy/easy-random
