The endpoints provided by this library are:

| Endpoint  | Description                                                                  |
|-----------|------------------------------------------------------------------------------|
| `/health` | Returns a JSON response containing results from user-defined health checks.  |
| `/info`   | Returns a JSON response containing the running application name and version. |
| `/env`    | Returns a JSON response describing the application's environment             |

# Health Endpoint

The health endpoint which is available at `/health` allows a developer to register and carry out health checks on application dependencies such as databases, caching and other services the developer wishes. This endpoint is useful on its own for administrators to quickly validate application health however it is also extremely useful when used by an external monitoring system or as a health check for a load balancer.

The health endpoint can be activated using the `UseActuatorHealthEndpoint()` IApplication builder extension method.

Health checks are simple functions that can be registered like so:

Define check methods:
```
public static HealthResponse SampleHealthCheckOperation()
{
    return HealthResponse.Unhealthy("Sample operation failed");
}

public static HealthResponse SampleHealthCheckOperation2()
{
    return HealthResponse.Unhealthy(new { msg = "I'm ok", info = "Some useful info"  });
}
```

Register checks:
```
HealthCheckRegistry.RegisterHealthCheck("SampleOperation", () => SampleHealthCheckOperation());
HealthCheckRegistry.RegisterHealthCheck("SampleOperation2", () => SampleHealthCheckOperation2());
```

The `RegisterHealthCheck` method will take any valid function expression as long as it returns a `HealthResponse` response object which may also contain an optional string or object to include in the endpoint's JSON output.

See the bundled health checks in this library and the sample asp.net application for working examples.

A health endpoint with several registered checks returns output similar to the following:

```
{
  "IsHealthy": false,
  "Results": [
    {
      "Name": "MyCustomMonitor",
      "Check": {
        "IsHealthy": true,
        "Message": "Test Message"
      }
    },
    {
      "Name": "MyCustomMonitor2",
      "Check": {
        "IsHealthy": true,
        "Message": "Test Message2"
      }
    },
    {
      "Name": "SampleOperation",
      "Check": {
        "IsHealthy": false,
        "Message": "Sample operation failed"
      }
    }
  ]
}
```

Should any checks fail, a 503 service unavailable status code is returned to the client.

# Information Endpoint

The information endpoint available at `/info` simply prints the application assembly name and version. This is useful for verification purposes.

The info endpoint can be activated using the `UseActuatorInfoEndpoint()` IApplication builder extension method.

Example output:

```
{
  "Name": "DotnetActuatorMiddleware.Sample",
  "Version": "1.0.0.0"
}
```

# Environment Endpoint

Available at `/env`, then environment endpoint returns detailed information about the application's runtime environment.

Details returned by the endpoint include:

- Operating system name and version
- Process ID, start time and process uptime in seconds
- Command line used to start the process
- Environment variables and values visible to the process
- Application configuration (Only if using the ConfigurationRegistry static wrapper bundled with this library)

The environment endpoint can be activated using the `UseActuatorEnvironmentEndpoint()` IApplication builder extension method.

# Access restrictions

All endpoints exposed by this library support the ability to restrict access by IP to provide a measure of security however it is strongly encouraged that access to these endpoints be restricted upstream either in a reverse proxy such as Nginx or a load balancer.

IP restrictions can be enabled by calling the `EnableActuatorIpAllowList` IApplication builder extension method in one of two ways:

By providing a comma-separated list of CIDRs:
```
app.EnableActuatorIpAllowList("10.0.0.0/8,192.168.0.0/16,172.16.0.0/12");
```

By providing a list of `IPAddressRange` objects 
```
using NetTools; // Provided by the IPAddressRange Nuget package which this package brings in as a dependency

var ipRangeList = new List<IPAddressRange>();
ipRangeList.Add(IPAddressRange.Parse("10.0.0.0/8"));
ipRangeList.Add(new IPAddressRange(IPAddress.Parse("192.168.1.1")));

app.EnableActuatorIpAllowList(ipRangeList);
```

see [https://github.com/jsakamoto/ipaddressrange/blob/master/README.md](https://github.com/jsakamoto/ipaddressrange/blob/master/README.md) for more details on how the IPAddressRange object can be used.