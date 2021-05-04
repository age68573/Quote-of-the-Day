# Anomaly: Rating Service Failure

This simulated anomaly does the following

1. Tells the rating service to start generating a new type of log every 3 seconds.  The template for the log is:

```
WARNING - memory checksum doesn't match {{WORD}}`
```
Where `{{WORD}}` is a randomly generated word.  An example of such a log entry might be:

```
WARNING - memory checksum doesn't match lorum`
```
Then there is a pause for 100 seconds.

2. The simulated memory usage is increased (new mean: 3548570), and ramps up to this usage over a 10 second period.  Next increase the CPU (new mean: 0.60 or 60%), again ramping up to this value over a 10 seconds period of time.  Finally the delay in the rating api response is increased to 0.8 seconds (nominally).  After these adjustments, the use case pauses for 2 minutes.

3. Next the API response, simulated CPU and memory usage are increased again, nearing physical limits.  The use cases pauses for another 2 minutes.

4. The new log entry generation is stopped, and the use case is paused for just one second.

5. The rating service is stopped.  No incomgin or outgoing communication is allowed.  No metrics are generated (that service is stopped too).  The use case pauses for 2 minutes.

6. The sytem is reset.  The service is turned back on, and all metrics are returned to thier factory settings.





## Grafana View

![Grafana view of metrics during Rating Failure use case](images/ratings_grafana.png)

## Source

```json
{
    "id": "mem_failure_ratings",
    "name": "Mem leak in rating service",
    "description": "This use case navigates to the QotD home page, then clicks on the link to view a Random quote.  Then follows the link to the biography about the author.",
    "type": "anomaly",
    "steps": [
        {
            "name": "Start new repeating log warning about memory checksum every 3 seconds",
            "type": "add_logger",
            "service": "rating",
            "log": {
                "id": "log1",
                "template": "WARNING - memory checksum doesn't match {{WORD}} ",
                "fields": {
                    "WORD": {
                        "type": "word"
                    }
                },
                "repeat": {
                    "mean": 3000,
                    "stdev": 100,
                    "min": 2000,
                    "max": 4000
                }
            },
            "delay": 100000
        },
        {
            "name": "Increase memory usage (still under limit)",
            "type": "metric",
            "service": "rating",
            "metric": "mem",
            "value": {
                "mean": 3548570, 
                "stdev": 1000000, 
                "min":104857, 
                "max":4718592
            },
            "ramp": 100000
        },
        {
            "name": "Increase cpu usage (still under limit)",
            "type": "metric",
            "service": "rating",
            "metric": "cpu",
            "value": {
                "mean": 0.6, 
                "stdev": 2, 
                "min": 0.4, 
                "max":1
            },
            "ramp": 100000
        },
        {
            "name": "Increase service delay (0.8s)",
            "type": "metric",
            "service": "rating",
            "metric": "apiRes",
            "value": {
                "mean": 800,
                "stdev": 200,
                "min": 200,
                "max": 1100
            },
            "ramp": 100000,
            "delay": 120000
        },
        {
            "name": "Increase average memory usage (hit limit most of the time)",
            "type": "metric",
            "service": "rating",
            "metric": "mem",
            "value": {
                "mean": 4254850, 
                "stdev": 1000000, 
                "min":3004857, 
                "max":4718592
            },
            "ramp": 100000
        },
        {
            "name": "Increase cpu usage (hit limit most of the time)",
            "type": "metric",
            "service": "rating",
            "metric": "cpu",
            "value": {
                "mean": 0.95, 
                "stdev": 1, 
                "min": 0.9, 
                "max":1
            },
            "ramp": 100000
        },
        {
            "name": "Increase service delay again (1.1s)",
            "type": "metric",
            "service": "rating",
            "metric": "apiRes",
            "value": {
                "mean": 1100, 
                "stdev": 200, 
                "min": 800, 
                "max": 1500
            },
            "ramp": 100000,
            "delay": 120000
        },
        {
            "name": "Stop new logger",
            "type": "remove_logger",
            "service": "rating",
            "logid": "log1",
            "delay": 1000
        },
        {
            "name": "Stop service",
            "type": "service_action",
            "service": "rating",
            "action": "stop",
            "delay": 60000
        },
        {
            "name": "Start service",
            "type": "service_action",
            "service": "rating",
            "action": "start",
            "delay": 1000
        },   
        {
            "name": "Reset mem",
            "type": "reset_metric",
            "metric": "mem",
            "service": "rating"
        },
        {
            "name": "Reset cpu",
            "type": "reset_metric",
            "metric": "cpu",
            "service": "rating"
        },
        {
            "name": "Reset api",
            "type": "reset_metric",
            "metric": "apiRes",
            "service": "rating"
        }
    ]
}
```