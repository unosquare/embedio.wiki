# Upgrade guide for v2 users

## Upgrading your webserver initialization

## Breaking changes
* New Assembly name `EmbedIO.dll`.
* New Assembly with unit Testing support classes and `TestWebServer`: `EmbedIO.Testing.dll`.
* Remove Routing Strategy: everything is using Regex resolution of routes.
* Remove `return bool` for WebModule, a new pipeline is available
* Remove `return bool` or `return Task<bool>`  for WebAPI Methods, you can return anything and the serializer will take control.

### WebAPI upgrade details.

1 - It's important to remove all your `return bool` or `return Task<bool>` because they may be serialized and, if you already write a stream to the Response output, will throw an exception.