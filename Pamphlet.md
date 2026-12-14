## DTOs
Data Transfer Objects
- Use to transfer data between different layers of an application
- Typically contain a subset of the properties in the domain model
- For example transferring data over a network

#### Advantage of DTOs
1. Separation of concerns
2. Performance
3. Security
4. Versioning

---

## Asynchronous Programming
Allows the program to continue executing other tasks while waiting for long running operation to complete, resulting in a much better performance and responsiveness.
This means that long running operations such as database queries, file operations and etc, will be executed without blocking the main thread, allowing the application to continue responding to user requests.

- Traditional Syncronous programming - program execution is blocked
- Poor performance (Synchronous programming) 
- ```Async/await``` keywords
- More requests

---

## Repository Pattern

It's a design pattern to separate the data access layer from the application.
- It also provides a standard **interface** which is a  ```interface``` class for accessing and managing data in the database without exposing the underlying implementation detail to the rest of the application.
- It helps create abstraction. Repository pattern typically involves creating an abstraction layer between the application and the data store, which is implemented by a concrete repository class. The repository class is responsible for perfoming CRUD operations on the data-store(Database) and it exposes a set of methods that the application can use to interact with the data.

```mermaid
flowchart TB

D{Dbcontext} --> S

subgraph S[" "]
    direction LR
    A[Controller] --> B[Repository] --> C[(Database)]
end

style S fill:none,stroke:none
```

- Repositories can be added in between the controller and the database so that all the operations on the database is then handled by the repository.
- The ```DbContext``` class is injected inside the **Repository** rather than inside the ```Controller```, And then it is the **Repository** that then injects in the ```Controller```.

#### Benefits
1. **Decoupling** the data access layer from the rest of the app, which make it easier to maintain and test the app.
2. **Consistency**: providing a standard interface for accessing data which improves the consistency and readability of the code.
3. **Performance**: We can always improve the performance of the code by using caching, batching or ...
4. **Multiple data sources (switching)**: which allows the application to switch between different data sources without affecting the application logic.

---

## AutoMapper

**AutoMapper** is a .NET library that maps data between objects, such as database entities (or Domain Models and View Models) and DTOs, using matching property names and configurable rules.
With help of **AutoMapper** you can create mappings between the source and destination objects in a centralized location which can be used throughout your application.
This reduces the need for manually copying values between objects, and you can help to make your code more maintainable and error prone.
It can be intergrated into you app using NuGet packages and configuared using its fluent Api.

Define mapping with ```CreateMap<Source, Destination>()```, then use ```IMapper``` to perform them.

- Object-to-object mapping
- Simplification
- Map between DTOs and Domain Models and Vice-versa
- Quite powerful apart from just simple object-to-object mapping

### Basic Usage

To use AutoMapper, follow these steps:

1. Install AutoMapper: Use NuGet to add AutoMapper to your project.
```
bash

dotnet add package AutoMapper
```

2. Define Mappings: Create a mapping configuration using ```CreateMap<Source, Destination>()```.
```
csharp

var config = new MapperConfiguration(cfg => 
{
    cfg.CreateMap<SourceClass, DestinationClass>();
});
```
3. Perform Mapping: Use the ```IMapper``` interface to execute the mapping.

```
csharp

var mapper = config.CreateMapper();
var destinationObject = mapper.Map<DestinationClass>(sourceObject);
```

---

## Navigation Properties
In Entity Framework, navigation properties are properties that allow us to navigate from one domain model to another.
or also from one entity to another entity in a relational database.
1. Navigation properties are used to define relationships between entities, such as one-to-many, many-to-many, and one-to-one relationships.
2. Navigation properties are defined as properties in a C# class that represent the related entity or collection of entities.
3. Navigation properties are typically defined using the ```virtual``` keyword, which allows Entity Framework to create a proxy class that can be used to lazy load related entities.
4. They are typically defined in a form of an object or a collection of objects that reference another entity or collection of entities.

### Example
If you have a ```Walk``` entity that has a relationship with a ```Difficulty``` entity and a ```Region``` entity, you can define navigation properties in the ```Walk``` class to allow you to navigate to the related entities:

```
csharp
public class Walk
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public double LengthInKm { get; set; }
        public string? WalkImageUrl { get; set; }

        public Guid DifficultyId { get; set; }
        public Guid RegionId { get; set; }

        // Navigation Properties
        public Difficulty Difficulty { get; set; }
        public Region Region { get; set; }
    }
```


## Model Validation

We need to have model validation on the endpoints that we expose and receive data.

Model validation in ASP.NET Core checks bound input against rules such as required fields, formats and value ranges before an action or page handler runs.
Use data-annotation attributes or custom validation. Then check ```ModelState``` that is valid with ```[ApiController]```, invalid API model automatically receive 400 BadRequest response.

## Filtering

Filtering is a common requirement in ASP.NET Core web applications where clients want to retrieve Only a subset of data from the server based on a certain criteria.

Filters in ASP.NET Core run code before or after specific stages of MVC or Razor Pages request processing, helping handle cross-cutting tasks such as authorization, logging, caching, and exception handling. Common types include authorization, resource, action, exception, and result filters; endpoint filters are used with Minimal APIs.

- Filter types

    - Authorization:
    	- Check access early and stop an unauthorized request.
    - Resource:	
        -   Run around much of the filter pipeline; useful for caching or short-circuiting before model binding.
    - Action:
        - Run before and after an MVC controller action, for tasks such as logging or validation.
    - Exception:
    	- Handle exceptions raised during MVC action processing.
    - Result:
    	- Run before or after an action result is executed, such as to adjust response details.
    - Endpoint:
    	- Add logic around Minimal API endpoint handlers.


## Sorting

Sorting is a common requirement in ASP.NET Core web APIs as when client wants to retrieve data from the server in a specific order.

- Web API sorting:
    - For APIs, clients can send a query parameter such as ```sortby=rating desc, title asc```.
    - The server can apply the requested order to an ```iQueryable``` before returning results.

- Approaches: 
    - Switch over known fields:
        - No extra package, but each sortable field must be added in code.
    - Dynamic LINQ:
        - Accepts field names at runtime but requires a package and validation.
    - Hand-build expression trees:
        - avoids an extra package but takes more code to maintain.

Validate requested fields against the entities allowed properties. This helps handle invalid field names safely.


## Pagination

Pagination is an important feature that is frequently used in ASP.NET Core Web APIs to limit the amount of data returned to the client.
It allows us to divide large data sets into smaller chunks or pages, which makes it easier for clients to consume nd navigate through the data.
Pagination in ASP.NET Core returns a large collection in smaller chunks, typically using query parameters such as ```pageNumber``` and ```pageSize```.
With EF Core, apply a stable sort followed by ```skip()``` and ```take()``` before fetching results; for large data sets, cursor-based **keyset pagination** can be more efficient than **offset pagination**

- Offset pagination:
    - Apply a stable sort, then EF Core's ```Skip()``` and ```Take()``` before loading the data.
    - For example, page 2 with 10 records per page skips 10 records and returns next 10.
    - This approach supports jumping directly to a chosen page, which suits table with page numbers.
    - At deep pages, the database may need to scan and skip many rows, making requests slower.

- Response metadata:
    - The page response can include both the requested records and information that helps their client navigate.
        - ```Items``` -> Records on the current page
        - ```PageIndex``` -> Current page number
        - ```TotalPages``` -> Number of pages available
        - ```HasPreviousPage``` -> Whether earlier page exists
        - ```HasNextPage``` -> Whether a later page exists

- Keys pagination:
    - For large datasets or feed-style navigation, cursor-based keyset pagination can be more efficient.
    - The client sends a value from the last record it received, such as an ID and the API filters for records after that value. 
    This avoids using a large offset, but does not support jumping directly to an arbitrary page.

- Implementation tips:
    - Sort consistently before applying pagination.
    - Use a unique or otherwise stable ordering.
    - Keep the query as ```iQueryable``` until ```Skip()``` and ```Take()``` are applied. So, filtering and paging run in the database.
    - Consider keyset pagination when users mainly move forward or backward through a large result set