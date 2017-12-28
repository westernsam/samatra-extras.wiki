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
* AsyncResult's a bit clunky - why can't I just return a Future?
* Not obvious how to return custom types from a Route 
* although ScalatraTest is useful, the tests are a bit slow and they also mean we have multiple jetty versions in the (test) classpath

So we built our own thing where the routes looked a bit like Scalatra, but didn't have the bits we didn't like. 

## Why samatra, samatra-extras, samatra.g8 and samatra-testing

Samatra is minimal and only depends on servlet-api and websocket-api. It's just routing with some support for caching and async.

Samatra-extra is a hotpotch of code we've used and find useful win projects. It has loads of dependencies but helps with: 
* setting up a jetty server
* route printing on start up (click to go to route in intellij)
* logging
* metrics
* async http
* templating (msutache)

Samatra-testing is a testing library for unit testing of controllers and functional testing of applications.  It doesn't require a server to be spun up. You can actually test any servlet with this.

samatra.g8 is a giter8 template for a new samatra project. 

## Why Future not Task (scalaz, monix, other)

Futures are far from perfect (no cancellation, [break referential transparency](https://www.reddit.com/r/scala/comments/3zofjl/why_is_future_totally_unusable/)), but I felt that they were not so broken that we should include another dependency in Samatra. Disagree? I'm happy to consider support for other types that represent latency. 
