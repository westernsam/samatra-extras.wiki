# Welcome to the samatra-extras cookbook!

## Start a new project
```bash
./sbt new git@github.com:springernature/samatra.g8
```
## Running

### from the command line
```bash
source .runenv ; ./sbt run
```

### from intellij
Add the following to the VM options and run the Main
```
-javaagent:tools/property-loading/loadenv.jar=.runenv 
```

## Define some routes (named path params and regex)

```scala
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits._

object MyController extends Controller {
  get("/himynameis/:name") { req => s"hi ${req.captured("name")}" }
  get("^/year/(\\d\\d\\d\\d)$".r) { req => s"hell0 the year ${req.captured(0)}" }
}
```

## Working with XML

## Working with Json

## Working with Futures

## Combining Http requests into a response

## Working with templates (mustache)

## Headers, caching, and cookies

## Streaming

## Adding your own HttpResp types

## statsd metrics

## logging

## Unit testing a controller

## Functional testing an application

## In memory wiremock and webdriver

## Jetty specific stuff
### static resources
### error page
### gzip
### jmx
### http2
### configuring the webserver

