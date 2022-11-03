
---------
## To Mock a child  module, while testing a Parent module:

#### Setup the Mock at top level, outside any function, directly
```
  // import ...
  // Soon after 'imports' do below mock declaration at top level, ie. NOT inside any func(), including any beforeAll():-

  // WARNING: below mock function name MUST begin with prefix mock...else it doesn't seem to work
  const mockPropsCaptorer_XXXMYCOMPONENTXXX = jest.fn();

  // @ts-ignore // To resolve lint error on 'props' missing a 'type' definition

  // WARNING: below jest.mock invocation MUST happen at TOP level, NOT inside any HELPER function. Else mocking doesn't seem to work
  jest.mock('./<<relative-to-test-file>>/XXXMYCOMPONENTXXX', () => (props) => {
  
  // Ref-1. Capture 'props' into an EXTERNAL mock func, is ONE thing we do here, as that is later used in test
  mockPropsCaptorer_XXXMYCOMPONENTXXX(props);

  // Ref-2. PRINT simplified html is SECOND thing we can do here, so that mocked component prints some HTML. 
  // We can assert later that Parent document contains mocked child  
  return <div>--html--XXXMYCOMPONENTXXX</div>
});
```
#### Print the HTML to view it, inside test
  ```
  // Print HTML during Test, with MAX buffer limit
   screen.debug(undefined, Infinity);
   // OR use System ENV var -> DEBUG_PRINT_LIMIT

  ```

#### Ref-1. Assert correct 'props' were passed to the mocked component, inside test
  ```
  expect(mockPropsCaptorer_XXXMYCOMPONENTXXX).toHaveBeenCalledWith({'enter-anything-first-time-to-let-test-throw-expected-val':''});
  ```

 
 #### Ref-2. Assert mocked component HTML was rendered, in test
  ```
  // Assert component was rendered inside dome >> 
   expect(screen.getByText('--html--XXXMYCOMPONENTXXX')).toBeInTheDocument();
  ```




