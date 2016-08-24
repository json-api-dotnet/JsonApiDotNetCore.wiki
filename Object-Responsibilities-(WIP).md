## Middleware

### JsonApiMiddleware

_Responsibilities_
- [x] Pass the request onto the JsonApiService with the HttpContext and the IServiceProvider
- [ ] If the request is handled, end the pipeline, else invoke the next operation



## Services

### JsonApiService

_Responsibilities_
- [x] Determines whether or not the current route should be handled by the service
- [x] Handles the current route by calling the appropriate controller method
- [ ] Uses a serializer to convert the entity returned by the controller to a JsonApiDocument
- [ ] Writes the response out and returns success to the Middleware
- [ ] Deserializes the request body to a JsonApiDocument



## Configuration

### JsonApiModelConfiguration
_Responsibilities_
- [x] Sets the namespace
- [x] Sets the DbContext to use
- [x] Creates a list of possible routes (modelType, pathString, property name on the context)
- [x] Gets the controller method identifier (modelType, route, request method, remaining path members) for a route uri and request method



## Controllers



## Attributes