## Pass arguments to the constructor
`class AWSService{ 	 public AWSService(String url, int timeout) { 	 .... 	}  } `
`@Test`
`public void test() {         AWSServicesrv= mock(AWSService.class, withSettings().useConstructor("url", 0));   when(srv.request()).thenCallRealMethod();`
    
`}`

## want to call the original method when testing
Mockito provides CALLS_REAL_METHODS. It's a way to create a partial mock object that calls real methods.
`AppleService appleService = mock(AppleService.class, Mockito.CALLS_REAL_METHODS);
appleService.somemethod() //will call original method
`
CALLS_REAL_METHODS only works for methods that are not stubbed, if methods are stubbed then they will return the stubbed response.
