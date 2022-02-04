The library comes with a handful of bundled health checks for developer convenience.

All of the below health checks are simply static methods that can be registered with the health endpoint as per the "Endpoints" wiki page or even just used individually on their own.

# Elasticsearch

The Elasticsearch health check attempts to connect to an Elasticsearch server or cluster and retrieve its health status.

The check will return healthy as long as the application can connect and the cluster status is not "red".

**Elasticsearch.Net** must be installed in your project to use the Elasticsearch health check.

## Usage:

### Simple usage (single server, no auth)
```csharp
Uri[] serverUris = { new Uri("http://server:9200/") };

ElasticsearchHealthCheck.CheckHealth(serverUris);
```

### Multiple servers
```csharp
Uri[] serverUris = { 
    new Uri("http://server1:9200/"),
    new Uri("http://server2:9200/"),
    new Uri("http://server3:9200/")
};

ElasticsearchHealthCheck.CheckHealth(serverUris);
```

### Basic authentication
```csharp
Uri[] serverUris = { 
    new Uri("http://server1:9200/"),
    new Uri("http://server2:9200/"),
    new Uri("http://server3:9200/")
};

ElasticsearchHealthCheck.CheckHealth(serverUris, username: "elastic", password: "changeme");
```

# MySQL

The MySQL health check attempts to connect to a server using a provided connection string and sends a query to the server that retrieves the hostname, port and server version.

**Mysql.Data** must be installed in your project to the use MySQL health check.

## Usage

```csharp
string connString = "Server=localhost;Database=testdb;Uid=root;Pwd=r00t;";

MySqlHealthCheck.CheckHealth(connString);
```