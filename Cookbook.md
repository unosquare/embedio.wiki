# Cookbook

This cookbook includes common tasks and solutions for EmbedIOv3.

- [Reading from a POST body as a dictionary (application/x-www-form-urlencoded)](#reading-from-a-post-body-as-a-json-payload-applicationjson)
- [Reading from a POST body as a JSON payload (application/json)](#reading-from-a-post-body-as-a-json-payload-applicationjson)
 - [Reading from a POST body as a FormData (multipart/form-data)](#reading-from-a-post-body-as-a-formdata-multipartform-data)
 - [Writing a binary stream](#writing-a-binary-stream)
- [How to turn off logging](#how-to-turn-off-logging)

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
        var data = HttpContext.GetRequestFormDataAsync(CancellationToken);
	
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
        var data = HttpContext.GetRequestDataAsync<MyData>(CancellationToken);
	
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
            => controller.HttpContext.GetRequestDataAsync(RequestDeserializer.Json<GridDataRequest>, controller.CancellationToken);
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

There is [another solution](http://stackoverflow.com/questions/7460088/reading-file-input-from-a-multipart-form-data-post) but it requires this [Microsoft Nuget](https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Client).

# Writing a binary stream

You can open the Response Output Stream with the extension [OpenResponseStream]().

```csharp
    [Route(HttpVerbs.Get, "/binary")]
    public async Task<true> GetBinary() 
    {
	// Call a fictional external source
	using (var stream = HttpContext.OpenResponseStream())
                await stream.WriteAsync(dataBuffer, 0, 0, CancellationToken);
		
	return true;
    }
```

## How to turn off logging
EmbedIO uses [SWAN](https://github.com/unosquare/swan)'s `Terminal` to display all messages. You can disable them or change the verbosity by modifying the `Terminal` settings.

```csharp
Terminal.Settings.DisplayLoggingMessageType = LogMessageType.None;
```