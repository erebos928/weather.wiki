Nodejs project structure:
The architecture conforms the model, controller, service and repository model.
### Model
In model directory there is mongoose model. This model is a javascript class that represents a collection on mongodb. This class provides required operations (CRUD) on the collection. The application instantiates this class with the concret data to perform the required operation.
### Controller
Its role is to receive a request and to pass it to appropriate service to be processed and return back the response. The logic of how the requests are dispatched resides on routes. Every route is a mapping between a http method, a url pattern and a processor function.
### Service
The real business logic resides in service. The service no longer deals with communication issues and structs (like http request). It specifically focuses on business logic and may be requests the database.
### Repository
The database interactions are done here.(CRUD)