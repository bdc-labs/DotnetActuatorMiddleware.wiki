The endpoints provided by this library are:

| Endpoint  | Description                                                                  |
|-----------|------------------------------------------------------------------------------|
| `/health` | Returns a JSON response containing results from user-defined health checks.  |
| `/info`   | Returns a JSON response containing the running application name and version. |
| `/env`    | Returns a JSON response describing the application's environment             |
| `/quartz` | Returns a JSON response containing the status of any registered Quartz schedulers |

# Health Endpoint

The health endpoint which is available at `/health` allows a developer to register and carry out health checks on application dependencies such as databases, caching and other services the developer wishes. This endpoint is useful on its own for administrators to quickly validate application health however it is also extremely useful when used by an external monitoring system or as a health check for a load balancer.

The health endpoint can be activated using the `UseActuatorHealthEndpoint()` IApplication builder extension method.

Health checks are simple functions that can be registered like so:

Define check methods:
```csharp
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
```csharp
HealthCheckRegistry.RegisterHealthCheck("SampleOperation", () => SampleHealthCheckOperation());
HealthCheckRegistry.RegisterHealthCheck("SampleOperation2", () => SampleHealthCheckOperation2());
```

The `RegisterHealthCheck` method will take any valid function expression as long as it returns a `HealthResponse` response object which may also contain an optional string or object to include in the endpoint's JSON output.

See the bundled health checks in this library and the sample asp.net application for working examples.

Should any checks fail, a 503 service unavailable status code is returned to the client.

## Example output

```json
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

# Information Endpoint

The information endpoint available at `/info` simply prints the application assembly name and version. This is useful for verification purposes.

The info endpoint can be activated using the `UseActuatorInfoEndpoint()` IApplication builder extension method.

## Example output

```json
{
  "Name": "DotnetActuatorMiddleware.Sample",
  "Version": "1.0.0.0"
}
```

# Environment Endpoint

Available at `/env`, the environment endpoint returns detailed information about the application's runtime environment.

Details returned by the endpoint include:

- Operating system name and version
- Process ID, start time and process uptime in seconds
- Command line used to start the process
- Environment variables and values visible to the process
- Application configuration (Only if using the ConfigurationRegistry static wrapper bundled with this library)

The environment endpoint can be activated using the `UseActuatorEnvironmentEndpoint()` IApplication builder extension method.

## Example output

```json
{
    "ProcessId": 914115,
    "ProcessStartTime": "2022-02-03T23:34:59.39+10:00",
    "ProcessUptimeSecs": 55.3541703,
    "CommandLine": "/home/testuser/DotnetActuatorMiddleware/src/DotnetActuatorMiddleware.Sample/bin/Debug/net6.0/DotnetActuatorMiddleware.Sample.dll",
    "Hostname": "localhost.localdomain",
    "Os": "Linux (Oracle Linux Server)",
    "OsVersion": "8.5",
    "FrameworkVersion": "6.0.1",
    "EnvironmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "PWD": "/home/testuser/DotnetActuatorMiddleware/src/DotnetActuatorMiddleware.Sample",
        "HOSTNAME": "localhost.localdomain",
        "DOTNET_MODIFIABLE_ASSEMBLIES": "debug",
        "ASPNETCORE_URLS": "https://localhost:7121;http://localhost:5223",
        "LANG": "en_AU.UTF-8",
        "HOME": "/home/testuser",
        "USER": "testuser",
        "LOGNAME": "testuser",
        "DOTNET_ROOT": "/usr/lib64/dotnet"
    },
    "ApplicationConfiguration": {
        "memorySource": {
            "key1": "value1",
        },
        "jsonSource": {
            "key1": "value1",
            "outerkey:innerkey": "new value"
        }
    }
}
```

# Quartz Endpoint

Available at `/quartz`, the Quartz endpoint returns detailed information about any registered schedulers.

The endpoint will show the following details for each job inside each registered scheduler:

| Property                     | Description                                                                                     |
|------------------------------|-------------------------------------------------------------------------------------------------|
| `Name`                       | Job name as defined at creation time                                                            |
| `Group`                      | Job group as defined at creation time                                                           |
| `Description`                | Job description, will be null if job has description                                            |
| `JobClass`                   | Underlying job class                                                                            |
| `LastRunSuccessful`          | Whether last run was successful, can be null if job doesn't contain required data (see below)   |
| `LastRunErrorMessage`        | Last error message, can be null if job doesn't contain required data (see below)                |
| `ConcurrentExecutionAllowed` | Whether or not multiple job instances are allowed to run concurrently                           |
| `PersistJobData`             | Whether or not job data is persisted across runs                                                |
| `Triggers`                   | List of triggers attached to this job                                                           |

Each trigger has the following details:

| Property           | Description                                                                                                          |
|--------------------|----------------------------------------------------------------------------------------------------------------------|
| `Name`             | Trigger name as defined at creation time                                                                             |
| `Group`            | Trigger group name as defined at creation time                                                                       |
| `Description`      | Trigger description, will be null if trigger has description                                                         |
| `LastFireTimeUtc`  | UTC timestamp indicating when the trigger last ran, will be null if the trigger hasn't run yet                       |
| `NextFireTimeUtc`  | UTC timestamp indicating when the trigger will run next, will be null if the trigger doesn't have next run scheduled |
| `FinalFireTimeUtc` | UTC timestamp indicating the final time the trigger will run, will be null if the trigger is set to repeat forever   |
| `EndTimeUtc`       | UTC timestamp indicating when the trigger must stop firing, defines final boundary for this trigger to fire          |

The above properties are directly populated from the scheduler so please refer to the Quartz.NET documentation for details on their potential behaviour.

A registered job will not show in the endpoint if it has no triggers attached.

A registered scheduler will not show in the endpoint if it has no jobs attached.

## Show job last run information

The endpoint can show whether the last run of a job was successful and also provides a field to show an error message if the last run failed.

Unfortunately Quartz does not provide an interface to retrieve such information so it is up to the job implementation to provide the data to the
actuator library via Quartz's JobDataMap.

This library provides extension methods to Quartz's IJobExecutionContext object in order to easily mark a job as failed or successful as well to provide custom output data such as an error message string and a custom output object that is serialized to JSON and included in endpoint's output.

In addition to the below snippets the sample projects and method level documentation tags provide more information.

### Code examples

```csharp
[PersistJobDataAfterExecution]
public class SomeJob : IJob
{
    public async Task Execute(IJobExecutionContext context)
    {
        var doSomething = DoSomethingHere();

        if(doSomething  == false)
        {
            context.MarkJobFailed("There was an error");
        }
        else
        {
            context.MarkJobSuccessful("Job succeeded");
            // or provide an object
            context.MarkJobSuccessful(new { message = "Success" });               
        }
    }
}
```

The last error message and last error UTC timestamp are persisted even after a subsequent successful execution to avoid masking any potential errors.

## Example output

```json
{
    "Schedulers": {
        "DefaultQuartzScheduler": {
            "SchedulerStatus": "STARTED",
            "Jobs": [
                {
                    "Name": "successfulJob",
                    "Group": "group1",
                    "Description": null,
                    "JobClass": "SuccessfulJob",
                    "LastRunSuccessful": true,
                    "LastErrorTimeUtc": null,
                    "LastRunErrorMessage": null,
                    "LastRunOutput": null,
                    "ConcurrentExecutionAllowed": true,
                    "PersistJobData": true,
                    "Triggers": [
                        {
                            "Name": "successTrigger",
                            "Group": "group1",
                            "Description": null,
                            "LastFireTimeUtc": "2022-02-04T06:58:48.8669249+00:00",
                            "NextFireTimeUtc": "2022-02-04T06:58:58.8669249+00:00",
                            "FinalFireTimeUtc": null,
                            "StartTimeUtc": "2022-02-04T06:58:38.8669249+00:00",
                            "EndTimeUtc": null
                        }
                    ]
                },
                {
                    "Name": "failingJob",
                    "Group": "group1",
                    "Description": null,
                    "JobClass": "FailingJob",
                    "LastRunSuccessful": false,
                    "LastErrorTimeUtc": "2022-02-04T06:58:48.8704489+00:00",
                    "LastRunErrorMessage": "There was an error",
                    "LastRunOutput": null,
                    "ConcurrentExecutionAllowed": true,
                    "PersistJobData": true,
                    "Triggers": [
                        {
                            "Name": "failTrigger",
                            "Group": "group1",
                            "Description": null,
                            "LastFireTimeUtc": "2022-02-04T06:58:48.8697774+00:00",
                            "NextFireTimeUtc": "2022-02-04T06:58:58.8697774+00:00",
                            "FinalFireTimeUtc": null,
                            "StartTimeUtc": "2022-02-04T06:58:38.8697774+00:00",
                            "EndTimeUtc": null
                        }
                    ]
                },
                {
                    "Name": "jobWithOutput",
                    "Group": "group1",
                    "Description": null,
                    "JobClass": "JobWithObject",
                    "LastRunSuccessful": true,
                    "LastErrorTimeUtc": null,
                    "LastRunErrorMessage": null,
                    "LastRunOutput": {
                        "message": "Job succeeded"
                    },
                    "ConcurrentExecutionAllowed": true,
                    "PersistJobData": true,
                    "Triggers": [
                        {
                            "Name": "outputTrigger",
                            "Group": "group1",
                            "Description": null,
                            "LastFireTimeUtc": "2022-02-04T06:58:48.8699234+00:00",
                            "NextFireTimeUtc": "2022-02-04T06:58:58.8699234+00:00",
                            "FinalFireTimeUtc": null,
                            "StartTimeUtc": "2022-02-04T06:58:38.8699234+00:00",
                            "EndTimeUtc": null
                        }
                    ]
                }
            ]
        }
    }
}
```

# Access restrictions

All endpoints exposed by this library support the ability to restrict access by IP to provide a measure of security however it is strongly encouraged that access to these endpoints be restricted upstream either in a reverse proxy such as Nginx or a load balancer.

IP restrictions can be enabled by calling the `EnableActuatorIpAllowList` IApplication builder extension method in one of two ways:

By providing a comma-separated list of CIDRs:
```csharp
app.EnableActuatorIpAllowList("10.0.0.0/8,192.168.0.0/16,172.16.0.0/12");
```

By providing a list of `IPAddressRange` objects 
```csharp
using NetTools; // Provided by the IPAddressRange Nuget package which this package brings in as a dependency

var ipRangeList = new List<IPAddressRange>();
ipRangeList.Add(IPAddressRange.Parse("10.0.0.0/8"));
ipRangeList.Add(new IPAddressRange(IPAddress.Parse("192.168.1.1")));

app.EnableActuatorIpAllowList(ipRangeList);
```

see [https://github.com/jsakamoto/ipaddressrange/blob/master/README.md](https://github.com/jsakamoto/ipaddressrange/blob/master/README.md) for more details on how the IPAddressRange object can be used.