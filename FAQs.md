## Why Samatra
Why build another web framework in Scala? Surely scalatra, akka http, http4s have it covered?

Well mainly vanity but... we used Scalatra in the past, and we liked these things:
* built on top of servlet-api - easy to reuse bit of infrastructure from jetty (gzip, http2, jmx, static resources)
* easy to get at underlying servlet gubins HttpServletRequest / HttpServletResponse
* Regex in routes 
* fairly vanilla Scala
* Scalatra testing of controllers
* performance was good (enough for us)
* we could with not too much difficulty read the source code

but there were things that rankled:

* Exceptional control flow (halt(500) throws?)
* magic fields to set content-type="" in the middle of controllers
* AsyncResult's a bit clunky - why can't i just return a Future?
* Not obvious how to return custom types from a Route 
* although ScalatraTest is useful, the tests are a bit slow and they also mean we have multiple jetty versions in the (test) classpath

So we built our own thing where the routes looked a bit like Scalatra, but didn't have the bits we didn't like. We then built a testing library that doesn't require a jetty server to be spun up (you can actually test Scalatra servlets with this), and Samatra-extra with all the useful bit and bobs we found we'd used. Samatra was born.

