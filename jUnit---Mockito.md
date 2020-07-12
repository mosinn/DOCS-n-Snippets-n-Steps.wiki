### If we expect method under test  will throw and exception
 @Test(expected = NameNotFoundException.class)

###Mockito Wiki:
[https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)

### CHAINED METHODS testing
 @Mock(answer = Answers.RETURNS_DEEP_STUBS)

### MVC
## Spring Boot CONTROLLER jUnit4
Controller must be tested using 
* @RunWith(SpringRunner.class)
* @SpringBootTest
* @AutoConfigureMockMvc
* ...class...
* @Autowire MockMvc mockMvc
