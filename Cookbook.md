# Cookbook

This cookbook includes common tasks and solutions for EmbedIOv3.

- [Example of a GET Request](#example-of-a-get-request)
- [Reading from a POST body as a dictionary (application/x-www-form-urlencoded)](#reading-from-a-post-body-as-a-json-payload-applicationjson)
- [Reading from a POST body as a JSON payload (application/json)](#reading-from-a-post-body-as-a-json-payload-applicationjson)
- [Reading from a POST body as a FormData (multipart/form-data)](#reading-from-a-post-body-as-a-formdata-multipartform-data)
- [Writing a binary stream](#writing-a-binary-stream)
- [How to turn off logging](#how-to-turn-off-logging)
- [Set custom Error page](#set-custom-error-page)


## Example of a GET Request

```csharp
    [Route(HttpVerbs.Get, "/ping")]
    public async Task<string> TableTennis()
    {
        return "pong";
    }
```
Parameters can be added with the `QueryField` attribute.
```csharp
    //hello?username=Elvis
    [Route(HttpVerbs.Get, "/hello")]
    public async Task<string> Hello([QueryField] string username)
    {
        return $"Hello {username}";
    }
```

## Reading from a POST body as a dictionary (application/x-www-form-urlencoded)

For reading a dictionary from an HTTP Request body inside a WebAPI method you can add an argument to your method with the attribute `FormData`.

```csharp
    [Route(HttpVerbs.Post, "/data")]
    public async Task PostData([FormData] NameValueCollection data) 
    {
        // Perform an operation with the data
        await SaveData(data);
    }
```

Or you can use [GetRequestFormDataAsync](#) extension method if you are working in a custom Web Module. This method works directly from `IHttpContext` and returns the key-value pairs sent by using the Content-Type 'application/x-www-form-urlencoded'.

```csharp
    [Route(HttpVerbs.Post, "/data")]
    public async Task PostData() 
    {
        var data = HttpContext.GetRequestFormDataAsync();
	
        // Perform an operation with the data
        await SaveData(data);
    }
```

# Reading from a POST body as a JSON payload (application/json)

For reading a JSON payload and deserialize it to an object from an HTTP Request body you can use [GetRequestDataAsync<T>](#). This method works directly from `IHttpContext` and returns an object of the type specified in the generic type.

```csharp
    [Route(HttpVerbs.Post, "/data")]
    public async Task PostJsonData() 
    {
        var data = HttpContext.GetRequestDataAsync<MyData>();
	
        // Perform an operation with the data
        await SaveData(data);
    }
```

An alternative is creating a custom Attribute implementing `IRequestDataAttribute` interface. This interface requires the implementation of a method receiving an instance of the WebAPI Controller and returning a `Task<T>`. For example, you can use the following attribute to deserialize the content of the POST body into a `GridDataRequest` object from [Tubular](https://github.com/unosquare/tubular-dotnet):

```csharp
    [AttributeUsage(AttributeTargets.Parameter)]
    public class JsonGridDataRequestAttribute : Attribute, IRequestDataAttribute<WebApiController, GridDataRequest>
    {
        public Task<GridDataRequest> GetRequestDataAsync(WebApiController controller)
            => controller.HttpContext.GetRequestDataAsync(RequestDeserializer.Json<GridDataRequest>);
    }
```

This attribute can be used in the argument of a Controller method:

```csharp
    [Route(HttpVerbs.Post, "/people")]
    public async Task<object> PostPeople([JsonGridDataRequest] GridDataRequest gridDataRequest)
        => gridDataRequest.CreateGridDataResponse((await _dbContext.People.SelectAllAsync()).AsQueryable());
```

This way is effective if you are using the same type in multiple methods.

# Reading from a POST body as a FormData (multipart/form-data)

EmbedIO doesn't provide the functionality to read from a Multipart FormData stream. But you can check the [HttpMultipartParser Nuget](https://www.nuget.org/packages/HttpMultipartParser/) and connect the Request input directly to the HttpMultipartParser, very helpful and small library.

A sample code using the previous library:

```csharp
    [Route(HttpVerbs.Post, "/upload")]
    public async Task UploadFile()
    {
        var parser = await MultipartFormDataParser.ParseAsync(Request.InputStream);
        // Now you can access parser.Files
    }
```

There is [another solution](http://stackoverflow.com/questions/7460088/reading-file-input-from-a-multipart-form-data-post) but it requires this [Microsoft Nuget](https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Client).

# Writing a binary stream

You can open the Response Output Stream with the extension [OpenResponseStream]().

```csharp
    [Route(HttpVerbs.Get, "/binary")]
    public async Task GetBinary() 
    {
	// Call a fictional external source
	using (var stream = HttpContext.OpenResponseStream())
		await stream.WriteAsync(dataBuffer, 0, 0);
    }
```

## How to turn off logging

We moved the logging from SWAN to a new class `Logger`. You can Register or Unregister log targets, by default the `ConsoleLogger` is enabled in the startup. You can Unregister using:

```csharp
Logger.UnregisterLogger<ConsoleLogger>();
```

## Set custom Error page

EmbedIO can handle two types of HTTP Exceptions, one by Webserver and another by `WebModule` by using the same extension method `HandleHttpException`. So you can set a general handler and/or specific handler by each module. The following snippet shows how to set a custom handler for a Webserver:

```csharp
    var server = new WebServer(8877);

    // use this method to set a callback
    server.HandleHttpException(async (ctx, ex) => {
        ctx.Response.StatusCode = ex.StatusCode;

        switch (ex.StatusCode)
        {
            case 404:
                await ctx.SendStringAsync("Your content", "text/html", Encoding.UTF8);
                break;
            default:
                // Handle other HTTP Status codes or call the default handler 'SendStandardHtmlAsync'
                await ctx.SendStandardHtmlAsync(ex.StatusCode);
                break;
        }
    });
```