# Cookbook

This cookbook includes common tasks and solutions for EmbedIOv3.

- [Reading from a POST body as a dictionary (application/x-www-form-urlencoded)](#reading-from-a-post-body-as-a-json-payload-applicationjson)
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

## How to turn off logging
EmbedIO uses [SWAN](https://github.com/unosquare/swan)'s `Terminal` to display all messages. You can disable them or change the verbosity by modifying the `Terminal` settings.

```csharp
Terminal.Settings.DisplayLoggingMessageType = LogMessageType.None;
```