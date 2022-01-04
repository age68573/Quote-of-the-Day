# Quote of the Day - Version 4.0

The Quote of the Day (QotD) application is demonstration micro-service application, specifically for use with IBM Watson AIOps.  It is optionally instrumented for Instana, and provides a wealth of logs and metrics (Prometheus compatible).

## What it does

The application itself is very simple.  Navigate to the home page and you will be greeted with a quote from a famous (or nearly famous) person that has been selected for the current day of the year.  The quotes come from a database of over 500 quotes, and have been categorized by genre. Each quote is rated (with a banner of stars). The user can then optionaly request a new random quote, or request the quote in PDF form.  The user can click on the authors link to get a short biography and picture (graciously obtained from wikipedia).

In this latest release (4.0) the entire application has been refactored and re-architected to support multiple replicas of individual services.  This enables the application to support increasing loads and overall volume.  The Anomaly Generator, now named, more accurately; the Anomaly Inducer has an improved user interface that allows the direct control over all the possible anomalies; CPU, Memory, Latency, Call Response Status and Loggers.

The most significant change in the app is not in the user interface or user functionality, which has remained the same from the previous version, but rather the user of a shared `npm` package that manages all the anomaly features.  This new package makes it easier to develop additional services while centralizing the "anomaly" features of the app.

![home page](images/home_page.png)

In a small change from the previous version, all author bios and images are now included.  The previous version intentionally left a few out so as to generate the ocassional, and realistic errors.  Now that the ability to directly control the frequency of non 2xx responses, the missing information is no longer needed.

In addition to the application itself there is a load generator and anomaly inducer (formerly anomaly generator, or use case generator), that is expected to be deployed with the application.  The load generator continously generates user activity via a headless instance of Firefox as controlled by Selenium.  Generating a load like this enables the application to embed the Javascript necessary for Instana Website monitoring (which is supported).

## Installation

This latest version of the app now has a Helm 3 chart that can be used to deploy to openshift clusters.  This application does not have a helm chart (yet), nor has an operator been written for Kubernetes deployments.  Therefore you will need to manually deploy the components directly from yaml files.

[Helm3 Deployment](helm_deployment.md)

[Manual Deployment](manual_deployment.md)

[Prometheus Configuration](prometheus_config.md)

## Service Architecture

The QotD application is spread out over 7 services and one database, as shown in the figure below.  The engraving service is an optional component and typically not part of the default installation, since it is expected to connect to an already configured ACE restpoint.

![Service dependencies overview](images/service-dependencies.png)

The arrows in the diagram indicate a dependency, or more specifically they represent a call from the one component to another.  All calls in the outward function of this application are HTTP REST (GET) calls.

Each service generates its own logs and provides metrics.  Prometheus compatible metrics can be scraped off of each service at the `/metrics` endpoint.  Each service is also instrumented for Instana, which also collects metrics.

![Instana view](images/instana_dependencies.png)

## Components

Each service in this demo application is managed by its own GitLab project.  A common node package contains a framework for developing a QotD service such that it is capable of generating anomalies, as specified by the Anomaly Inducer (formerly Anomaly Generator).  This package is managed by the built in package management capabilities of GitLab.

![Instana view](images/generic_service.png)

Anomalous behaviors can be any of the following.

- CPU usage
- Memory Usage
- Latency
- HTTP response codes (i.e. 400, 404, 500, ...)
- Log message frequencies or new log messages

When it comes to CPU, memory and latency, the changes are real.  For example to increase the CPU usage, the code continuously computes random numbers.  Memory consumption is produced by creating large arrays and stuffing them with integer values (which not surprisingly causes a temporary increase in CPU usage).  Every business service already has a built in latency of 100ms, but this can extended with the anomaly inducer to about 1.5 seconds.

### Web 

The [web](https://gitlab.com/quote-of-the-day/qotd-web) component is the web front end of the application and the starting point for all scenarios in the application.  It is implemented as a Node.js Express application, and like all the service components has additional APIs that are called by the anomaly generator, which can introduce new log messages, modify the CPU and memory metrics as well as modify the built in time delay of every API (and web) call.

### Quote 

The [quote](https://gitlab.com/quote-of-the-day/quote-service) service provides the quotes to the web tier.  It queries a MariaDB database with over 500 quotes in it.  The quote database includes only the quote, author name and genre.  It does not include author bio information.  This is provided by the author service.

### Rating

The [rating]() service provides a rating.  The rating is actually randomly generated, but conceptually the information might come from another database.  The rating is 0 to 5 stars, with half stars allowed, which effectively permits an integer value of 0 to 10 (inclusive).

### Author

The [author]() service provides biographical information of an author.  A link around the author's name driects the browser to the author's page.  The web front end calls the author service to get the author's biographical information (as found on Wikipedia), and also calls it for the author's image.  The author service then calls the image service to get an actual image (if available).  

### Image

The [image]() service provide JPG images of authors. Not all authors have an image available, in which case a placeholder is returned.

### PDF

The [pdf]() service generates a new PDF resource with the quote and author name in it.  The PDF is generated on the fly with the help of the [`pdf-lib` module](https://www.npmjs.com/package/pdf-lib). 

## Load Scenarios

The [load generator](https://gitlab.com/quote-of-the-day/qotd-load-generator) is now Selenium based.  That means the invocations of the actual web application are done with an internal (headless) browser (currently Firefox on Linux). The invocations have realistic delays in them, making a typical use case.  For example the view quote and print pdf, scenario takes about 6 seconds to execute.

There are 7 separate use cases that make up the entire suite that cover all the functionality of the application.  A maximm rate of about 90 runs of the suite per hour is expected. This can be lowered by changing an environment variable in the deployment configuration. 

Each of the runs include realistic time delays of about two seconds before the next click is made.  This makes each suite take from 38 to 85 seconds to complete, depending on local conditions and expected variations in application behavior.  

Each run of the suite generates approximately 190 log entries across all the components.  Running at full capacity one instance of the load generator will generate about 17k logs per hour.  You can increase this amount by running multiple instances of the generator. Do this by editing the `qotd-load` Deployment yaml and increase the number of replicas.  Make sure that the `AUTOSTART` environment is set to true, otherwise the new instances won't automatically start generating a load.

## Anomaly Scenarios

More involved scenarios can be defined and run against the application, with the ability to manipulate the metrics, response time and introduce new log entries.  The following scenarios have been pre-defined.  Future releases of this application (assuming anyone uses it), will make it much easier to define your own scenarios and add it to the Use Case generator application.

**TODO**


## Managing Anomalies (Use Cases)

You can add your own anomalies to the default list included with this app.  These anomalies (use cases) must be constructed as JSON objects and uploaded to this application.  See the documentation of the [Anomaly Generator](anomaly_inducer.md) for details.
