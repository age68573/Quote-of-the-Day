# Quote of the Day

The Quote of the Day (QotD) application is demonstration microservice application, specifically for use with IBM Watson AIOps.  It is optionally instrumented for Istana, and provides a wealth of logs and metrics (Prometheus compatible).

## What it does

The application itself is very simple.  Navigate to the home page and you will be greeted with a quote from a famous (our nearly famous) person that has been selected for the current day of the year.  The quotes come from a database of over 500 quotes, and have been categorized by genre. Each quote is rated (with a banner of stars). The user can then optionaly request a new random quote, or request the quote in PDF form.  Finally the user can click on the authors link to get a short biography and picture (graciously obtained from wikipedia).

![home page](images/home_page.png){: .shadow}

Some of the authors bio's and pictures don't exist and these will result in errors added to the log.  This is expected, and part of the overall function of the app.

## Service Architecture

The QotD application is spread out over 6 services and one database, as shown in teh figure below.  The "ratings db" is conceptual, the actual implementation for the ratings service is just a random number generator - in some ways truer to life.   

![Service dependencies overview](images/service-dependencies.png){: .shadow}

The arrows in the diagram indicate a dependency, or more specifically they represent a call from the one component to another.  All calls in the outward function of this application are HTTP REST (GET) calls.

Each service generates its own logs.  Each service also provides Prometheus compatible metrics of the underlying Node.js environment, but more importantly with some custom metrics that are varied when simulating a service or application failure.

### Service Metrics



## Web Front End

## Services

The web service provides the main user interface.

### Quote

### Author

### Image

### Ratings

### PDF




### Service Dependencies



Author missing:  

author/29
author/4582
author/8159