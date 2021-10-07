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

### SPRING @Value injection approaches - Easiest is ReflectionTestUtils.setField
- https://stackoverflow.com/questions/17353327/populating-spring-value-during-unit-test
- ReflectionTestUtils.setField (No SpringBoot test runner needed and no config creation needed)
- Non Spring Boot Spring

`@RunWith(SpringJUnit4ClassRunner.class)`
`@ContextConfiguration(classes = FooTest.Config.class)`
`@TestPropertySource(properties = {`
    `"some.bar.value=testValue",`
`})`
`public class FooTest {`

  `@Value("${some.bar.value}")`
  `String bar;`

  `@Test`
  `public void testValueSetup() {`
    `assertEquals("testValue", bar);`
  `}`


  `@Configuration`
  `static class Config {`

    `@Bean`
    `public static PropertySourcesPlaceholderConfigurer propertiesResolver() {`
        `return new PropertySourcesPlaceholderConfigurer();`
    `}`

  `}`

 `}`

- OR In case of SpringBoot we have following code

`@SpringBootTest`
`@SpringBootConfiguration`
`@RunWith(SpringJUnit4ClassRunner.class)`
`@TestPropertySource(properties = {`
    `"some.bar.value=testValue",`
`})`
`public class FooTest {`

  `@Value("${some.bar.value}")`
  `String bar;`

  `@Test`
  `public void testValueSetup() {`
    `assertEquals("testValue", bar);`
  `}`

`}`
 
### Some scenario where impossible to use mockito, like new object created inside private method, and by default, say we need that to return "our" data when interacted with in subsequent lines
https://newbedev.com/mocking-a-private-variable-that-is-assumed-to-exist
`PowerMockito.whenNew(Foo.class).withNoArguments().thenReturn(foo);`