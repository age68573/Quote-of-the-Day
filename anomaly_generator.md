# Anomaly generator

The Quote of the Day Anomaly Inducer is a separate Node.js web application that allows you to initiate anomalous behavior in any of the QotD services. Out of the box, the generator app comes with a few built in use case anomalies, but you can add your own.

As a point of notation a **use case** represents the set of steps that when executed, induce (or retract) specific anomalous behaviours in specific components.  An **anomaly** is a measurable variance in an applications performance along one particular dimension (i.e. cpu, memory, latency ...)

## JSON Use Case definition

Each use case is defined by JSON object.  The object has an identifier, name, description and an array of steps.  The identifier is any string (that can be used as a linux filename), and must be unique across all stored use cases.

```JSON
{
    "id": "a_ratings_failure",
    "name": "Rating service failure",
    "description": "This use case simulates a failure in the ratings service.",
    "steps": [
        ...
    ]
}
```

Each step describes an action that adjusts a varaibility point in the operation of the service.  These are not simulated actions.  If the varability point is to increase CPU usage, then the service is instructed to spend a lot of additional CPU cycles (computing random numbers) to the point that the increase is noticeable by the metrics collection system (i.e. Prometheus).

Variabilty Points (anomaly types)

- CPU usage
- Memory usage
- Endpoints
  - Latency
  - Call return status
  - Dependent Logger
- Independent log messages

## Step types

Each step object specified a `name` (which is used in the user interface as a type of description), and a `service` target.  The current set of service targets include `web`, `quote`, `rating`, `author`, `image`, `engraving`, and `pdf`.  The actual service endpoints are spcified in environment variabes for this application at runtime, so these scripts are portable across application instances.

Depending upon the type of step there may be additional parameters supplied.  The format and name of the parameters varies according to the step type.

# Adding and Removing Use Cases

Use cases must be defined as JSON objects, as described above.  The **Manager** page allows you to upload new use case definitions, and remove existing ones.

Pleas note that at the moment any uploaded use case are stored in the local pod.  Should the pod get destroyed and replaced, any added use cases will be lost (so keep a copy locally).

