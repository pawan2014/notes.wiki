## Pass arguments to the constructor
`
sfsdfd
`

## want to call the original method when testing
Mockito provides CALLS_REAL_METHODS. It's a way to create a partial mock object that calls real methods.
`AppleService appleService = mock(AppleService.class, Mockito.CALLS_REAL_METHODS);
appleService.somemethod() //will call original method
`
