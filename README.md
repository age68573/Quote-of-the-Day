# Quote of the Day - Version 4.0

The Quote of the Day (QotD) application is demonstration micro-service application, designed specifically for use with IBM Watson AIOps and Instana.  It is optionally instrumented for Instana, and provides Prometheus compatible metrics.

## What it does

The application itself is very simple.  Navigate to the home page and you will be greeted with a quote from a famous (or nearly famous) person that has been selected for the current day of the year.  The quotes come from a database of over 500 quotes, and have been categorized by genre. Each quote is rated (with a banner of stars). The user can then optionaly request a new random quote, or request the quote in PDF form.  The user can click on the authors link to get a short biography and picture (graciously obtained from wikipedia).  The final option is to order an engraving of the quote.  

In this latest release (4.0) the entire application has been refactored and re-architected to support multiple replicas of the individual services.  This enables the application to support increasing loads and overall volume.  The Anomaly Generator, now named, more accurately; the Anomaly Inducer has an improved user interface that allows the direct control over some of the possible anomalies; CPU, Memory, Latency.  The UI is still being developed to enable direct control over Call Response Status and dependent and independent loggers.

The most significant change in the app is not in the user interface or user functionality, which has remained the same from the previous version, but rather in the internal architecture.  The common "anomaly" features in each service are now managed as a separate `npm` package.  This new package makes it easier to develop additional services while centralizing the "anomaly" features of the app.

![home page](images/home_page.png)

In a small change from the previous version, all author bios and images are now included.  The previous version intentionally left a few out so as to generate the ocassional, and realistic errors.  Now that the ability to directly control the frequency of non 2xx responses, the missing information is no longer needed.  This means that the default installation should produce no internal errors, unless an anomaly has been induced.

In addition to the application itself there is a load generator and anomaly inducer (formerly anomaly generator, or use case generator), that is expected to be deployed with the application.  The load generator continously generates user activity via a headless instance of Firefox as controlled by Selenium.  Generating a load like this enables the application to embed the Javascript necessary for [Instana Website monitoring](https://www.ibm.com/docs/en/obi/current?topic=instana-monitoring-websites) (which is supported).

## Installation

The simplest way to install QotD on Kubernetes is with the Helm 3 chart. You can manually deploy the application with the individual YAML files (editing them as necessary).  A sample set of YAML is provided in the link below.  Finally if you are using the OpenShift built in Prometheus to collect the application metrics, instructions are available via the link below.

[Helm3 Deployment](helm_deployment.md)

[Manual Deployment](manual_deployment.md)

[Prometheus Configuration](prometheus_config.md)

## Service Architecture

The QotD application is spread out over 7 services and one database, as shown in the figure below.  

![Service dependencies overview](images/qotd_arch.png)

The arrows in the diagram indicate a dependency, or more specifically they represent a call from the one component to another.  All calls of this application are HTTP REST calls.

Each service generates its own logs and provides metrics.  Prometheus compatible metrics can be scraped off of each service at the `/metrics` endpoint.  Each service is also instrumented for Instana, which also collects metrics.

## Components

Each service in this demo application is managed by its own GitLab project. Each component is implemented with Node.js.  A common node package contains a framework for developing a QotD service such that it is capable of generating anomalies, as specified by the Anomaly Inducer (formerly Anomaly Generator).  This package is managed by the built in package management capabilities of GitLab.

Anomalous behaviors can be any of the following.

- CPU usage
- Memory Usage
- Latency
- HTTP response codes (i.e. 400, 404, 500, ...)
- Dependent and independent log messages

When it comes to CPU, memory and latency, the changes are real.  For example to increase the CPU usage, the code continuously computes random numbers.  Memory consumption is produced by creating large arrays and stuffing them with integer values (which not surprisingly causes a temporary increase in CPU usage).  Every business service already has a built in latency of 100ms, but this can extended with the anomaly inducer to about 1.5 seconds.

### Web 

The [web](https://gitlab.com/quote-of-the-day/qotd-web) component is the web front end of the application and the starting point for all scenarios in the application.  

### Quote 

The [quote](https://gitlab.com/quote-of-the-day/quote-service) service provides the quotes to the web tier and the PDF service.  It queries a MariaDB database with over 500 quotes in it.  The quote database includes only the quote, author name and genre.  It does not include author bio information.  This is provided by the author service.

### Rating

The [rating](https://gitlab.com/quote-of-the-day/qotd-ratings-service) service provides a rating.  The rating is randomly generated.  The rating is 0 to 5 stars, with half stars allowed, which effectively permits an integer value of 0 to 10 (exclusive).

### Author

The [author](https://gitlab.com/quote-of-the-day/qotd-author-service) service provides biographical information of an author.  A link around the author's name driects the browser to the author's page.  The web front end calls the author service to get the author's biographical information (as found on Wikipedia), and also calls it for the author's image.  The author service then calls the image service to get an actual image.  

### Image

The [image](https://gitlab.com/quote-of-the-day/qotd-image-service) service provide JPG images of authors.

### PDF

The [pdf](https://gitlab.com/quote-of-the-day/qotd-pdf-service) service generates a new PDF resource with the quote and author name in it.  The PDF is generated on the fly with the help of the [`pdf-lib` module](https://www.npmjs.com/package/pdf-lib).

## Load Scenarios

The [load generator](https://gitlab.com/quote-of-the-day/qotd-load-generator) is Selenium based.  That means the invocations of the actual web application are done with an internal (headless) browser (currently Firefox on Linux). The invocations have realistic delays in them, making a typical use case.  For example the view quote and print pdf, scenario takes about 6 seconds to execute.

There are 7 separate use cases that make up the entire suite that cover all the functionality of the application.  Each of the runs include realistic time delays of about two seconds before the next click is made.  This makes each suite take from 38 to 85 seconds to complete, depending on local conditions and expected variations in application behavior.  

Each run of the suite generates approximately 190 log entries across all the components.  Running at full capacity one instance of the load generator will generate about 17k logs per hour.  You can increase this amount by running multiple instances of the generator. Do this by editing the `qotd-load` Deployment yaml and increase the number of replicas.  Make sure that the `AUTOSTART` environment is set to true, otherwise the new instances won't automatically start generating a load.

## Anomaly Inducer

Each component (service) of the application polls the Anomaly Inducer component to see if it should be exhibiting any anomalous behaviour.

More involved scenarios can be defined and run against the application, with the ability to manipulate the metrics, response time and introduce new log entries.  The following scenarios have been pre-defined.  

### Quote, PDF, Web, Rating service cascade failure

This use case simulates a failure beginning in the quote service.  Later the failures cascade to pdf, ratings and web services.

### Image and Quote Service Issues

The image and quote services start experiencing cpu and latency issues.  New logs start appearing in both.

### Quote and PDF Service Issues

New log entries are added to quote and pdf services. Both also experience sharp increase in CPU and memory.

### Ratings service failures

The rating service experiences major problems across the board (log anomalies, latency, cpu, memory and increase of error status codes.

## Managing Anomalies (Use Cases)

You can add your own anomalies to the default list included with this app.  These anomalies (use cases) must be constructed as JSON objects and uploaded to this application.  See the documentation of the [Anomaly Inducer](anomaly_inducer.md) for details.
