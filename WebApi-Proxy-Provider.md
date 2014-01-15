### Install via NuGet
Extend your ASP.NET Web API service by installing this package from NuGet:
```csharp
Install-Package WebApiProxy
```

> Note: This package requires the core libraries of ASP.NET Web API (version 5 or higher)

### Usage
This extension provides a proxy endpoint in your service as `/api/proxies` that serves JavaScript and service metadata.

Given a Person API on the server:
```csharp
public class PeopleController : ApiController
{
    public Person[] Get() {
    }

    public Person Get(int id) {
    }
}
```
allows you to use it like this in JavaScript on the client:
```javascript
$.proxies.person.get()
  .done(function(people) {
    //do something with people
  });

$.proxies.person.get(2)
  .done(function(person) {
    //do something with person
  });
```

#### JavaScript proxy
Simply reference the proxy endpoint provided inside your HTML and you're good to go:
```html
<script src="/api/proxies" type="text/javascript"></script>
```

> This functionality was adopted from [ProxyApi](https://github.com/stevegreatrex/ProxyApi) - kudos to Stephen Greatrex :)

#### Getting the service Metadata
Invoke the service on its proxy endpoint `api/proxies` with the request header `X-Proxy-Type` as "metadata" and the service metadata including documentation will be in the response.

#### Excluding controllers
You can exclude your controllers by simply decorating them with the `ExcludeProxy` attribute