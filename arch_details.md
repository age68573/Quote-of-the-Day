# Quote of the Day Architecture Details

The QotD demo application is a collection of Node.js services and a MariaDB database. All of the services and database are pacakged as containers, and can be deployed just as containers on hosts.  The original intent however is for the application to be deployed to a Kubernetes cluster. 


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