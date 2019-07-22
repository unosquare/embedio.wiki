# Upgrade guide for v2 users

## Upgrading your webserver initialization

## Breaking changes
* New Assembly name `EmbedIO.dll`.
* New Assembly with unit Testing support classes and `TestWebServer`: `EmbedIO.Testing.dll`.
* Remove Routing Strategy: everything is using Regex resolution of routes.
* Remove return boolean for WebModule, a new pipeline is available
* Remove return boolean or Task<bool> for WebAPI Methods, you can return anything and the serializer will take control.