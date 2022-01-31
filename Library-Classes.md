The library exposes some convenience classes that are used internally by the endpoint code but may also prove useful to developers.

# ApplicationEnvironment

The `ApplicationEnvironment` class exposes a static `GetApplicationEnvironment` method that returns detailed information about the application's runtime environment in the form of an `ApplicationEnvironment` object.

This static method directly powers the `/env` endpoint so any information displayed on that endpoint is available in the result returned by `GetApplicationEnvironment`.

# ConfigurationRegistry

The `ConfigurationRegistry` class provides a static wrapper around the `Microsoft.Extensions.Configuration` configuration system allowing a developer to register configuration providers and then access them statically from anywhere.