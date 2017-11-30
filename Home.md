# Welcome to the samatra-extras cookbook!

## Start a new project
```bash
➜  projects ./sbt new git@github.com:springernature/samatra.g8            
Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=256M; support was removed in 8.0
[info] Loading global plugins from /home/sam/.sbt/0.13/plugins
[info] Updating {file:/home/sam/.sbt/0.13/plugins/}global-plugins...
[info] Resolving org.scala-sbt.ivy#ivy;2.3.0-sbt-2cf13e211b2cb31f0d3b317289dca70[info] Resolving org.fusesource.jansi#jansi;1.4 ...
[info] Done updating.
[info] Set current project to projects (in build file:/home/sam/projects/)
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
name [nameoftheproject]: myproject
package [com.yourcomp]: 

Template applied in ./myproject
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
```scala
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.extras.responses.XmlResponses._

object MyController extends Controller {
  
  get("/xml") { _ =>
    <xml></xml>
  }
}
```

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

