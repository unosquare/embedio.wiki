# Cookbook

This cookbook includes common tasks and solutions for EmbedIOv3.

- [Example of a GET Request](#example-of-a-get-request)
  - [Automatic serialization of results](#automatic-serialization-of-results)
  - [Asynchronous controller methods](#asynchronous-controller-methods)
- [Route parameters](#route-parameters)
  - [Using parametric routes](#using-parametric-routes)
  - [Optional route parameters](#optional-route-parameters)
- [URL query parameters](#url-query-parameters)
  - [Retrieving single parameters](#retrieving-single-parameters)
  - [Retrieving all parameters as a collection](#retrieving-all-parameters-as-a-collection)
- [Form values (`application/x-www-form-urlencoded`)](#form-values-applicationx-www-form-urlencoded)
  - [Retrieving single values](#retrieving-single-values)
  - [Retrieving all values as a collection](#retrieving-all-values-as-a-collection)
- [Reading a request body as JSON (`application/json`)](#reading-a-request-body-as-json-applicationjson)
- [Custom deserialization of request data (pass **anything** as a controller method parameter!)](#custom-deserialization-of-request-data-pass-anything-as-a-controller-method-parameter)
- [Multi-part forms and file uploads (`multipart/form-data`)](#multi-part-forms-and-file-uploads-multipartform-data)
- [Writing a custom response body](#writing-a-custom-response-body)
  - [Writing to the response body as a stream](#writing-to-the-response-body-as-a-stream)
  - [Writing to the response body as text](#writing-to-the-response-body-as-text)
- [Logging (turn off or customize)](#logging-turn-off-or-customize)
- [Setting a custom error page](#setting-a-custom-error-page)

## Example of a GET Request

Returning a simple value:

```C#
    [Route(HttpVerbs.Get, "/ping")]
    public string TableTennis()
    {
        return "pong";
    }
```

### Automatic serialization of results

Any returned value will be serialized and sent as response body.

The default serialization method uses [`Swan.Json`](https://unosquare.github.io/swan/#the-json-formatter). Serialization can be customized at module level by setting the [`Serializer`](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.WebApiModuleBase.html#EmbedIO_WebApi_WebApiModuleBase_Serializer) property.

### Asynchronous controller methods

If any asynchronous operations are involved, a [`Task<TResult>`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1) object can be returned:

```C#
    [Route(HttpVerbs.Get, "/ping")]
    public async Task<string> TableTennisAsync()
    {
        // You will probably want to do something more useful than this.
        await Task.Delay(500);

        return "pong";
    }
```

## Route parameters

### Using parametric routes

Routes can be parametric. Route parameters will be automatically passed as method parameters of the same name. If the type of the parameter is not `string` or `object`, the relevant part of the URL will be parsed and a `400 Bad Request` response will be sent to the client if parsing is not successful.

```C#
    // hello/paul
    [Route(HttpVerbs.Get, "/hello/{name}")]
    public string SayHello(string name)
    {
        return $"Hello, {name}";
    }
```

### Optional route parameters

A route parameters preceded by a question mark is considered optional.

```C#
    // orders/123 -> list of orders for customer id 123
    // orders/123/456 -> list of orders for customer id 123 containing item id 456
    [Route(HttpVerbs.Get, "/orders/{customerId}/{itemId?}")]
    public async IEnumerable<Order> RetrieveOrderListByCustomer(int customerId, int? itemId)
    {
        var orders = itemId.HasValue
            ? await Database.GetOrdersByCustomerAndItem(customerId, itemId)
            : await Database.GetOrdersByCustome(customerId);

        if (orders == null)
        {
            throw HttpException.NotFound("No orders were found in database.");
        }

        return orders;
    }
```

## URL query parameters

### Retrieving single parameters

URL query parameters can be retrieved as method parameters using the [`QueryField` attribute](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.QueryFieldAttribute.html).

```C#
    // hello?username=Elvis
    [Route(HttpVerbs.Get, "/hello")]
    public string Hello([QueryField] string username)
    {
        return $"Hello {username}";
    }
```

### Retrieving all parameters as a collection

The whole set of query parameters can be retrieved as a method parameter with the [`QueryData` attribute](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.QueryDataAttribute.html). Note that the parameter must be of type [`System.Specialized.NameValueCollection`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.specialized.namevaluecollection).

If the request has no query parameters, an empty `NameValueCollection` will be passed to the method.

```C#
    // hello?foo=bar&anything=at_all
    [Route(HttpVerbs.Get, "/hello")]
    public async Task<string> Hello([QueryData] NameValueCollection parameters)
    {
        var sb = new StringBuilder();
        foreach (var key in parameters.AllKeys)
        {
            await Task.Yield(); // Easy on the CPU
            sb.AppendLine($"Parameter '{key}' is '{parameters[key]}'.");
        }
        return sb.ToString();
    }
```

Query parameters can also be retrieved directly from the HTTP context, using the [`GetRequestQueryData` extension method](https://unosquare.github.io/embedio/api/EmbedIO.HttpContextExtensions.html#EmbedIO_HttpContextExtensions_GetRequestQueryData_EmbedIO_IHttpContext_).

```C#
    // hello?foo=bar&anything=at_all
    [Route(HttpVerbs.Get, "/hello")]
    public async Task<string> Hello()
    {
        var parameters = HttpContext.GetRequestQueryData();
        var sb = new StringBuilder();
        foreach (var key in parameters.AllKeys)
        {
            await Task.Yield(); // Easy on the CPU
            sb.AppendLine($"Parameter '{key}' is '{parameters[key]}'.");
        }
        return sb.ToString();
    }
```

## Form values (`application/x-www-form-urlencoded`)

### Retrieving single values

Form values can be retrieved as method parameters using the [`FormField` attribute](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.FormFieldAttribute.html).

```C#
    [Route(HttpVerbs.Post, "/login")]
    public async Task Login([FormField] string user, [FormField("pwd")] string password)
    {
        // Note that MyProgram.CheckCredentialsAsync is just an example, not part of EmbedIO.
        // We'll assume it returns Task<bool>.
        var location = await MyProgram.CheckCredentialsAsync(user, password) ? "/home" : "/loginFailed";

        throw HttpException.Redirect(location);
    }
```

### Retrieving all values as a collection

The whole set of form values can be retrieved as a method parameter with the [`FormData` attribute](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.FormDataAttribute.html). Note that the parameter must be of type [`System.Specialized.NameValueCollection`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.specialized.namevaluecollection).

If the request body contains no form data, an empty `NameValueCollection` will be passed to the method.

```C#
    [Route(HttpVerbs.Post, "/login")]
    public async Task Login([FormData] NameValueCollection data)
    {
        // Note that MyProgram.CheckCredentialsAsync is just an example, not part of EmbedIO.
        // We'll assume it returns Task<bool>.
        var location = await MyProgram.CheckCredentialsAsync(data["user"], data["pwd"])
            ? "/home"
            : "/loginFailed";

        throw HttpException.Redirect(location);
    }
```

Form data can also be retrieved directly from the HTTP context, using the [`GetRequestFormDataAsync` extension method](https://unosquare.github.io/embedio/api/EmbedIO.HttpContextExtensions.html#EmbedIO_HttpContextExtensions_GetRequestFormDataAsync_EmbedIO_IHttpContext_).

```C#
    [Route(HttpVerbs.Post, "/login")]
    public async Task Login()
    {
        // Note that MyProgram.CheckCredentialsAsync is just an example, not part of EmbedIO.
        // We'll assume it returns Task<bool>.
        var data = await HttpContext.GetRequestFormDataAsync();
        var location = await MyProgram.CheckCredentialsAsync(data["user"], data["pwd"])
            ? "/home"
            : "/loginFailed";

        throw HttpException.Redirect(location);
    }
```

## Reading a request body as JSON (`application/json`)

A request body, deserialized as JSON, can be retrieved as a method parameter using the [`JsonData` attribute](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.JsonDataAttribute.html).

If the request body cannot be deserialized to the type of the parameter, a `400 Bad Request` response will be sent to the client.

```C#
    public class Person
    {
        public string Name { get; set; }
        public int Age { get; set; }
    }

    // Request body: { "Name": "John"; "Age": 42 }
    [Route(HttpVerbs.Post, "/describe")]
    public string DescribePerson([JsonData] Person person)
    {
        return $"{person.Name} is {person.Age} years old.";
    }
```

A deserialized request body can also be retrieved directly from the HTTP context, using the [`GetRequestDataAsync<TData>` extension method](https://unosquare.github.io/embedio/api/EmbedIO.HttpContextExtensions.html#EmbedIO_HttpContextExtensions_GetRequestDataAsync__1_EmbedIO_IHttpContext_).

```C#
    public class Person
    {
        public string Name { get; set; }
        public int Age { get; set; }
    }

    // Request body: { "Name": "John"; "Age": 42 }
    [Route(HttpVerbs.Post, "/describe")]
    public async Task<string> DescribePerson()
    {
        var person = await HttpContext.GetRequestDataAsync<Person>();
        return $"{person.Name} is {person.Age} years old.";
    }
```

## Custom deserialization of request data (pass **anything** as a controller method parameter!)

The attributes used in the above examples are not based on some internal-use-only black magic. If an attribute that implements one or more of the following interfaces, if placed on a controller method parameter, will be automatically used to retrieve data from a request and inject it into the method call:

- [`IRequestDataAttribute<TController>`](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.IRequestDataAttribute-1.html) when the code to retrieve data is independent of the type of the parameter;
- [`IRequestDataAttribute<TController, TData>`](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.IRequestDataAttribute-2.html) when a specific parameter type is required to inject retrieved data;
- [`INonNullRequestDataAttribute<TController, TData>`](https://unosquare.github.io/embedio/api/EmbedIO.WebApi.INonNullRequestDataAttribute-2.html) same as the previous, to use when the retrieved data can never be `null`, to keep static analyzers happy.

All three interfaces are quite simple, each consisting of just one method. Refer to the linked documentation for more details. You can also have a look at the source code for the following classes to see how simple it is to create your own data-retrieving attributes:

- [`JsonDataAttribute`](https://github.com/unosquare/embedio/blob/v3.X/src/EmbedIO/WebApi/JsonDataAttribute.cs) (implementing `IRequestDataAttribute<TController>`)
- [`QueryDataAttribute`](https://github.com/unosquare/embedio/blob/v3.X/src/EmbedIO/WebApi/QueryDataAttribute.cs) and [`FormDataAttribute`](https://github.com/unosquare/embedio/blob/v3.X/src/EmbedIO/WebApi/FormDataAttribute.cs) (implementing `IRequestDataAttribute<TController, TData>`)
- [`QueryFieldAttribute`](https://github.com/unosquare/embedio/blob/v3.X/src/EmbedIO/WebApi/QueryFieldAttribute.cs) and [`FormFieldAttribute`](https://github.com/unosquare/embedio/blob/v3.X/src/EmbedIO/WebApi/FormFieldAttribute.cs) (implementing both `IRequestDataAttribute<TController>` and `IRequestDataAttribute<TController, TData>` - twice!)

## Multi-part forms and file uploads (`multipart/form-data`)

There is no built-in functionality in EmbedIO to read a multi-part form from a request body. However, you can use the [HttpMultipartParser library](https://www.nuget.org/packages/HttpMultipartParser/) to do that, as shown below.

```C#
    [Route(HttpVerbs.Post, "/upload")]
    public async Task UploadFile()
    {
        var parser = await MultipartFormDataParser.ParseAsync(Request.InputStream);

        // Now you can access parser.Files
        // ...
    }
```

## Writing a custom response body

### Writing to the response body as a stream

You can open the response body as a `Stream` with the [`OpenResponseStream` extension method](https://unosquare.github.io/embedio/api/EmbedIO.HttpContextExtensions.html#EmbedIO_HttpContextExtensions_OpenRequestStream_EmbedIO_IHttpContext_).

```C#
    [Route(HttpVerbs.Get, "/binary")]
    public async Task GetBinary()
    {
        // Call a fictional external source
        using (var stream = HttpContext.OpenResponseStream())
        {
            await stream.WriteAsync(dataBuffer, 0, 0);
        }
    }
```

### Writing to the response body as text

You can open the response body as a `TextWriter` with the [`OpenResponseText` extension method](https://unosquare.github.io/embedio/api/EmbedIO.HttpContextExtensions.html#EmbedIO_HttpContextExtensions_OpenResponseText_EmbedIO_IHttpContext_System_Nullable_Encoding__System_Boolean_System_Boolean_).

```C#
    [Route(HttpVerbs.Get, "/hello")]
    public async Task GetBinary()
    {
        using (var writer = HttpContext.OpenResponseText())
        {
            await writer.WriteAsync("Hello!");
        }
    }
```

## Logging (turn off or customize)

If all you want is to turn logging off, do this before initializing your web server:

```C#
Logger.UnregisterLogger<ConsoleLogger>();
```

Refer to the [documentation for `Swan.Logger`](https://unosquare.github.io/swan/api/Swan.Logging.Logger.html) for more detailed information, including how to log on files.

## Setting a custom error page

HTTP exceptions can be handled both at module level and at web server level.

Here's how toset a custom handler for a web server:

```C#
    var server = new WebServer(8877);

    server.HandleHttpException(async (context, exception) =>
    {
        context.Response.StatusCode = exception.StatusCode;

        switch (exception.StatusCode)
        {
            case 404:
                await context.SendStringAsync("Your content", "text/html", Encoding.UTF8);
                break;
            default:
                await HttpExceptionHandler.Default(context, exception);
                break;
        }
    });
```
