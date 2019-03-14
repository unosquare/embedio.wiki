# How to receive a Multi-part request

You can receive multi-part request if you include this static method (from http://stackoverflow.com/questions/7460088/reading-file-input-from-a-multipart-form-data-post):

```csharp
private static async Task ParseFiles(Stream data, string contentType, Action<string, Stream> fileProcessor)
        {
            var streamContent = new StreamContent(data);
            streamContent.Headers.ContentType = MediaTypeHeaderValue.Parse(contentType);

            var provider = await streamContent.ReadAsMultipartAsync();

            foreach (var httpContent in provider.Contents)
            {
                var fileName = httpContent.Headers.ContentDisposition.FileName;

                if (string.IsNullOrWhiteSpace(fileName))
                {
                    continue;
                }

                using (var fileContents = await httpContent.ReadAsStreamAsync())
                {
                    fileProcessor(fileName.Replace("\"", ""), fileContents);
                }
            }
        }
```

You need to include [WebApi Client Nuget](https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Client).

Also, you can check the [HttpMultipartParser Nuget](https://www.nuget.org/packages/HttpMultipartParser/) and connect the Request input directly to the HttpMultipartParser, very helpful and small.

# How to turn off logging
EmbedIO uses [SWAN](https://github.com/unosquare/swan)'s `Terminal` to display all messages. You can disable them or change the verbosity by modifying the `Terminal` settings.

```csharp
Terminal.Settings.DisplayLoggingMessageType = LogMessageType.None;
```

# Samples and Gists

* [itodorovic's Windows Forms minimal threading example](https://gist.github.com/itodorovic/745f44fde4ca4619c96a)