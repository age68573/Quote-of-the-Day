# Load Use Case: Daily

This is the simplest scenario.  The browser simply navigates to the home page, then pauses for approximately 3 seconds.  

```plantuml
@startuml
browser -> web: GET /
web -> quote: GET /daily
web -> rating: GET /rating/:id
browser -> web: GET /images/pdf.png
@enduml
```