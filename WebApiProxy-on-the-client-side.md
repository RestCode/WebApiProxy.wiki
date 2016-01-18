### Usage
This extension provides a proxy endpoint in your service (with `/api/proxies` as the default) that serves a JavaScript client (using JQuery) and/or service metadata.

The following examples will assume a Person API on the server:
```csharp
public class Person {
    public int Id { get; set; }
    public string Name { get; set; }
}

public class PeopleController : ApiController
{
    public Person[] Get() {
        ...
    }

    public Person Get(int id) {
        ...
    }
}
```

- [JavaScript with JQuery client](JavaScript-with-JQuery-client)
- [C# Client](C%23-client)