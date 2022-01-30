The library has some helper classes that it uses for producing data for the exposed endpoints such as the environment endpoint.

These helpers are public classes in the hope developers may find them useful.

# ApplicationEnvironment

The `ApplicationEnvironment` class exposes a static `GetApplicationEnvironment` method that returns detailed information about the application's runtime environment.

This static method directly powers the `/env` endpoint so any information displayed on that endpoint is available in the result returned by `GetApplicationEnvironment`.