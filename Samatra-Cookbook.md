# Welcome to the samatra-extras cookbook!

## Table of contents
* [Start a new project](#start-a-new-project)
* [Running](#running)
* [Define some routes ](#define-some-routes)
* [Working with XML](#working-with-xml)
* [Working with Json](#working-with-json)
* [Working with Futures](#working-with-futures)
* [Working with http requests](#working-with-http-requests)
* [Working with templates (mustache)](#working-with-templates-mustache)
* [I18n with templates](#i18n-with-templates)
* [Headers, Caching and Cookies](#headers-caching-and-cookies)
* [Streaming](#streaming)
* [Adding your own HttpResp's](#adding-your-own-httpresps)
* [Statsd](#statsd)
* [New Relic](#new-relic)
* [Logging](#logging)
* [Websockets](#websockets)
* [Unit testing a controller](#unit-testing-a-controller)
* [Functionally testing an application](#functionally-testing-an-application)
* [In memory wiremock](#in-memory-wiremock)
* [In memory htmlunitdriver](#in-memory-htmlunitdriver)
* [Jetty Specific Stuff](#jetty-specific-stuff)
  * [Static resources](#static-resources)
  * [Error pages](#error-pages)
  * [Gzip](#gzip)
  * [Https](#https)
  * [Basic Auth](#basic-auth)
  * [Http2](#http2)

## Start a new project
```bash
➜  projects ./sbt new springernature/samatra.g8            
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
Samatra embraces [12 factor apps](https://12factor.net/), specifically it supports ["The twelve-factor app stores config in environment variables"](https://12factor.net/config), by providing utilities for loading env variables using dark reflectomagic. Don't worry about it and add the following VM option when running from Intellij:
```
-javaagent:tools/property-loading/loadenv.jar=.runenv 
```
The giterate template also provides a .testenv for test prooperties.

## Define some routes 
Named path params and regex, GET, HEAD, POST - you can guess the rest.

```scala
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.{Controller, HeadersOnly}
import com.springer.samatra.routing.StandardResponses.Implicits._
import com.springer.samatra.routing.StandardResponses.Redirect

object MyController extends Controller {
  get("/himynameis/:name") { req => s"hi ${req.captured("name")}" }
  get("^/year/(\\d\\d\\d\\d)$".r) { req => s"hell0 the year ${req.captured(0)}" }

  head("/head") { _ => HeadersOnly("foo" -> "bar") }
  post("/post") { req => Redirect(s"/himynameis/${req.queryStringParamValue("name")}") }

  def main(args: Array[String]): Unit = {
    new WebServer(8080)
      .addHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(System.out)
      ).start()
  }
}
```

## Working with XML
```sbt
libraryDependencies += "com.github.springernature.samatra-extras" %% "samatra-extras-xml" % "v1.9.1"
```
```scala
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.extras.xml.XmlResponses.fromXmlResponse

object MyController extends Controller {
  get("/xml") { _ => <xml><hi></hi></xml> }

  def main(args: Array[String]): Unit = {
    new WebServer(8080)
      .addHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(System.out)
      ).start()
  }
}
```

## Working with Json

Samatra-extras comes with a primitive Map -> Json HttpResponse. However, If you plan to do lots with json it's recommended you [add your own HttpResp](#adding-your-own-httpresp-types) for your choice of json library

```scala
import com.springer.samatra.extras.core.json.JsonResponses.JsonResponse
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller

object MyController extends Controller {
  get("/json") { _ => JsonResponse(Map("a" -> "b")) }

  def main(args: Array[String]): Unit = {
    new WebServer(8080)
      .addHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(System.out)
      ).start()
  }
}
```

## Working with Futures
When you return a future from a controller, it's no longer run on the jetty thread. You need to specify an implicit execution context for the future to be run on. The future can wrap anything that can be converted into a HttpResp.

```scala
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.FutureResponses.Implicits._
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromString

import scala.concurrent.{ExecutionContext, Future}

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  get("/future-of-string") { _ =>
    Future {
      "SomeString"
    }
  }

  def main(args: Array[String]): Unit = {
    new WebServer(8080)
      .addHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(System.out)
      ).start()
  }
}
```

## Working with http requests
Samatra doesn't care what you do. But it'll go easier for you if you use async http client. 
If you use [async http client](https://github.com/AsyncHttpClient/async-http-client) as your http client you can [test in memory](#functional-testing-an-application), and your solution will be async, non-blocking and webscale

```scala

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClient, DefaultAsyncHttpClientConfig}
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture

import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.{ensureOk, ensureOkBodyAsString, ListenableFutureOps}
import scala.concurrent.ExecutionContext

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  val http: AsyncHttpClient = new DefaultAsyncHttpClient(new DefaultAsyncHttpClientConfig.Builder()
    .setFollowRedirect(true)
    .build()
  )

  def ipFromJson(json: String): String = json.substring(json.indexOf(""""origin": """") + 11, json.lastIndexOf('"'))

  get("/whoami") { _ =>
    for {
      ip <- http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFuture.map(ipFromJson)
      r <- http.prepareGet(s"https://www.whois.com/whois/$ip").execute(ensureOk).toFuture
    } yield r.getResponseBodyAsStream
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    ).start()
}
```

## Working with templates (mustache)
The inline template reader here is only for show; file and classpath loader are provided.
```sbt
libraryDependencies +="com.github.springernature.samatra-extras" %% "samatra-extras-mustache" % "v1.9.1"
```

```scala
import java.io.{Reader, StringReader}

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.templating.{TemplateRenderer, TemplateResponse}
import com.springer.samatra.extras.mustache.MustacheRenderer
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller

object MyController extends Controller {

  private val templateReader: String => Reader = _ =>
    new StringReader("""
      |<html>
      | <body>
      |   <h1>Hi there</h1>
      |   {{#case-class}}
      |     <p>Case classes can be used e.g. "{{field}}"</p>
      |   {{/case-class}}
      |   <p>Keys and values were: </p>
      |   <ul>
      |     {{#params}}
      |       <li>{{key}} = {{value}}</li>
      |     {{/params}}
      |   </ul>
      | </body>
      |</html>
    """.stripMargin )

  case class CaseClass(field: String)

  implicit val renderer: TemplateRenderer = new MustacheRenderer(Map(), templateReader, enableCache = true)

  get("/templates") { req =>
    TemplateResponse("example",
      Map(
        "case-class" -> CaseClass(field = "value"),
        "params" -> req.queryStringMap.map {
        case (k, v) => Map("key" -> k, "value" -> v.mkString(","))
      })
    )
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    ).start()
}
```
## I18n with templates
```scala
import java.io.{Reader, StringReader}

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.templating.TemplateResponse
import com.springer.samatra.extras.mustache.MustacheRenderer
import com.springer.samatra.extras.mustache.i18n.{I18N, InMemoryPropertiesLoader, Languages}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
object Templates extends Controller {

  private val templateReader: String => Reader = _ =>
    new StringReader(
      """
        |<html>
        | <body>
        |   <h1>{{#i18n}}hello-message{{/i18n}}</h1>
        | </body>
        |</html>
      """.stripMargin)

  val languages = new Languages(Map(
    //classpath loading one exists too
    "en-GB" -> new InMemoryPropertiesLoader(
      Map(
        "hello-message" -> "Hi there, {{#i18n}}nested-message{{/i18n}}",
        "nested-message" -> "my english friend"
      )),
    "es" -> new InMemoryPropertiesLoader(
      Map(
        "hello-message" -> "Hola, {{#i18n}}nested-message{{/i18n}}",
        "nested-message" -> "mi amigo espanol",
      ))
  )
  )

  implicit lazy val renderer: MustacheRenderer = new MustacheRenderer(Map.empty, templateReader, enableCache = false)

  get("/templates/:lang") { req =>
    val lang = req.captured("lang")

    TemplateResponse("_", Map(
      "i18n" -> new I18N(languages.translator(lang), renderer)
    ))
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", Templates)
      .printRoutesTo(System.out)
    ).start()
}
```

## Headers, caching, and cookies
Headers and Cookies should be fairly easy to work out from an example. There are 4 CachingStrategies 
* noStore = don't store anywhere
* noRevalidate = don't provide ETag support - cache with Private/Public visibility for optional maxAge
* revalidateWithStrongEtag = strong ETag with md5 of content returned. Good for saving on the wire but not for avoiding work
* revalidate = weak ETag using etagStrategy. This can save work - it's up to you to generate the ETag value from the request

```scala

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.CacheStrategies
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromString
import com.springer.samatra.routing.StandardResponses.{AddCookie, WithCookies, WithHeaders}

object MyController extends Controller {

  get("/caching") { _ =>
    WithHeaders("X-My-Header" -> "Value") {
      WithCookies(Seq(AddCookie("cookie", "value", domain = "mycorp.org"))) {
        CacheStrategies.revalidateWithStrongEtag() {
          "Result"
        }
      }
    }
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    ).start()
}
```

## Streaming
There's no specific abstraction provided for streaming. You can easily get the output stream from the underlying HttpServletResponse though. There is some help for streaming from async http client, as getResponseBodyAsStream consumes the whole response before turning it into a stream. 

```scala
import java.util.Random

import com.springer.samatra.extras.core.asynchttp.ByteStream
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Halt
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClient, DefaultAsyncHttpClientConfig}

import scala.concurrent.ExecutionContext

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  val http: AsyncHttpClient = new DefaultAsyncHttpClient(new DefaultAsyncHttpClientConfig.Builder()
    .build()
  )

  get("/infinite-stream") { _ =>
    val random = new Random()
    (_, resp) => {
      while (true)
        resp.getOutputStream.write(random.nextInt())
    }
  }

  get("/infinite-proxy") { _ =>
    ByteStream(http, http.prepareGet("http://localhost:8080/infinite-stream").build()) match {
      case Left(t) => Halt(500, Some(t))
      case Right(in) => fromInputStream(in)
    }
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    ).start()
}
```

## Adding your own HttpResp's
Easy. Controller routes must return a [HttpResp](https://github.com/springernature/samatra/blob/9e2ac8e12adbf7f7b6e5b4bf64b5f372c77c6fc4/src/main/scala/com/springer/samatra/routing/Routings.scala#L21). Implement one and optionally make it implicit. These can be used with Futures, Headers etc. Here's a worked example for Json4S JValue's:

```sbt
libraryDependencies += "org.json4s" %% "json4s-native" % "3.5.0"
```

```scala
import javax.servlet.http.{HttpServletRequest, HttpServletResponse}

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import javax.servlet.http.{HttpServletRequest, HttpServletResponse}
import com.springer.samatra.routing.Routings.{Controller, HttpResp}
import com.springer.samatra.routing.StandardResponses.WithHeaders
import org.json4s.JsonAST.{JObject, JString, JValue}
import org.json4s.native.JsonMethods._

import com.springer.samatra.routing.FutureResponses.Implicits._

import scala.concurrent.{ExecutionContext, Future}

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  implicit class Json4SResponse(json: JValue) extends HttpResp {
    override def process(req: HttpServletRequest, response: HttpServletResponse): Unit = {
      response.setContentType("application/json")
      response.setStatus(200)
      response.getWriter.write(pretty(render(json)))
    }
  }

  get("/json4s") { _ =>
    Future {
      WithHeaders("X-Served-By" -> "me") {
        JObject("a" -> JString("b"))
      }
    }
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    ).start()
}
```
## Statsd
If you're using statsd you're in luck! Samatra-extras comes with a lot of statsd telemetry included out of the box:
* Jvm and OS level stats
  * Heap
  * Non-heap
  * GC
  * thread info
  * uptime
  * file descriptor count and limit
  * num cpus
  * jetty_threads
* Web
  * 2xx, 3xx, 4xx, 5xx
  * total
  * response time
* Per Route
  * 2xx, 3xx, 4xx, 5xx
  * total
  * response time
* Http dependencies
  * 2xx, 3xx, 4xx, 5xx
  * total
  * response time
```scala
import com.springer.samatra.routing.Routings.Controller
import com.timgroup.statsd.{NonBlockingStatsDClient, StatsDClient}
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClientConfig}
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.ListenableFutureOps
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers._
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.extras.statsd.MetricsStatsdClient
import com.springer.samatra.extras.statsd.asynchttp.MetricsCollectingAsyncHttp
import com.springer.samatra.extras.statsd.jvm.{JvmMetricsCollector, JvmMetricsCollectorStatsDService}
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import com.springer.samatra.routing.FutureResponses.Implicits._
import com.springer.samatra.extras.statsd.jetty.MetricsHandlers.gzipWebAndRouteMetrics

import scala.concurrent.ExecutionContext

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  def ipFromJson(json: String): String = json.substring(json.indexOf(""""origin": """") + 11, json.lastIndexOf('"'))

  val statsd: StatsDClient = new NonBlockingStatsDClient(s"services.com.yourcomp.cf.${sys.env("ENV")}",
    sys.env.getOrElse("STATSD_HOST", "localhost"),
    sys.env.getOrElse("STATSD_PORT", "8080").toInt)

  val statsdClient: MetricsStatsdClient = MetricsStatsdClient.newStatsDClient(statsd, sys.env("ENV"))

  //record metrics on http dependencies
  val http: AsyncHttpClient = MetricsCollectingAsyncHttp(new DefaultAsyncHttpClientConfig.Builder()
    .setKeepAlive(true)
    .setFollowRedirect(true),
    statsdClient,
    req => req.getUri.getHost.replaceAll("\\.", "-")
  )

  //record jvm, os and jetty stats - every 10 seconds
  new JvmMetricsCollectorStatsDService(new JvmMetricsCollector, statsd, sys.env.getOrElse("CF_INSTANCE_INDEX", "LOCAL")).initialise()

  get("/whoami") { _ =>
    for {
      ip <- http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFuture.map(ipFromJson)
      r <- http.prepareGet(s"https://www.whois.com/whois/$ip").execute(ensureOk).toFuture
    } yield r.getResponseBodyAsStream
  }

  def main(args: Array[String]): Unit =
    new WebServer(8080)
      //record web and route metrics
      .addHandler(gzipWebAndRouteMetrics(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out), statsdClient)
    ).start()
}
```
```
2017-12-04 12:19:41,068 [AsyncHttpClient-2-1] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter dependency.httpbin-org.responses.2xx
2017-12-04 12:19:41,069 [AsyncHttpClient-2-1] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter dependency.httpbin-org
2017-12-04 12:19:41,072 [AsyncHttpClient-2-1] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Recording execution time metric (dependency.responsetime.httpbin-org, 262)
2017-12-04 12:19:41,796 [AsyncHttpClient-2-1] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter dependency.www-whois-com.responses.2xx
2017-12-04 12:19:41,796 [AsyncHttpClient-2-1] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter dependency.www-whois-com
2017-12-04 12:19:41,796 [AsyncHttpClient-2-1] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Recording execution time metric (dependency.responsetime.www-whois-com, 717)
2017-12-04 12:19:41,823 [scala-execution-context-global-26] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter webapp.requests
2017-12-04 12:19:41,823 [scala-execution-context-global-26] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter webapp.responses.2xx
2017-12-04 12:19:41,823 [scala-execution-context-global-26] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Recording execution time metric (webapp.responsetime, 1035)
2017-12-04 12:19:41,828 [scala-execution-context-global-26] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Incrementing metrics counter webapp._whoami.responses.2xx
2017-12-04 12:19:41,828 [scala-execution-context-global-26] INFO  c.s.s.e.metrics.MetricsStatsdClient$ - Recording execution time metric (webapp._whoami.responsetime, 1040)
```
## New Relic
Samatra-extras includes integration with [NewRelic](https://newrelic.com/). Wrap you jetty handler with NewRelicHandler to track samatra routes:

```scala
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, _}
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.newrelic.NewRelicHandler
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.FutureResponses.Implicits._
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClient, DefaultAsyncHttpClientConfig}

import scala.concurrent.ExecutionContext

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  def ipFromJson(json: String): String = json.substring(json.indexOf(""""origin": """") + 11, json.lastIndexOf('"'))

  //record metrics on http dependencies
  val http: AsyncHttpClient = new DefaultAsyncHttpClient(
    new DefaultAsyncHttpClientConfig.Builder()
      .setKeepAlive(true)
      .setFollowRedirect(true).build()
  )

  get("/whoami") { _ =>
    for {
      ip <- http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFuture.map(ipFromJson)
      r <- http.prepareGet(s"https://www.whois.com/whois/$ip").execute(ensureOk).toFuture
    } yield r.getResponseBodyAsStream
  }

  def main(args: Array[String]): Unit =
    new WebServer(8080)
      //wrap with NewRelicHandler
      .addHandler(NewRelicHandler(
      new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(System.out))
    ).start()
}
```

## Logging
Samatra-extras has built in support for logback classic. Extending EnvConfiguredLogging allows the LOGBACK_XML_PATH env property to set the logback xml configuration. [Sentry](https://docs.sentry.io/clients/java/modules/logback/), [log stash](https://github.com/logstash/logstash-logback-encoder) or whatever appenders you want can be set up there. Samatra-extras also provides a Logger trait for convenience. The example below also shows logging requests from jetty and aysnchttpclient.

```xml
<!--logback.xml, somewhere on the classpath-->
<configuration>
    <appender name="Console" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%date [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
   <logger name="com.springer.samatra.extras.statsd.asynchttp" level="DEBUG"/>
    <root level="${LOG_LEVEL}">
        <appender-ref ref="Console"/>
    </root>
</configuration>
```

```scala
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromString
import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture
import com.timgroup.statsd.{NonBlockingStatsDClient, StatsDClient}
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClientConfig}
import org.eclipse.jetty.server.Slf4jRequestLog
import org.eclipse.jetty.server.handler.RequestLogHandler
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.ensureOkBodyAsString
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.ListenableFutureOps
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.{LogBackEnvConfiguredLogging, Logger}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.extras.statsd.MetricsStatsdClient
import com.springer.samatra.extras.statsd.asynchttp.MetricsCollectingAsyncHttp

import scala.concurrent.ExecutionContext

object MyController extends Controller with LogBackEnvConfiguredLogging with Logger {
  self =>

  implicit val ex: ExecutionContext = ExecutionContext.global

  val statsd: StatsDClient = new NonBlockingStatsDClient(s"services.com.yourcomp.cf.${sys.env("ENV")}",
    sys.env.getOrElse("STATSD_HOST", "localhost"),
    sys.env.getOrElse("STATSD_PORT", "8080").toInt)

  val statsdClient: MetricsStatsdClient = MetricsStatsdClient.newStatsDClient(statsd, sys.env("ENV"))

  val http: AsyncHttpClient = MetricsCollectingAsyncHttp(new DefaultAsyncHttpClientConfig.Builder()
    .setKeepAlive(true)
    .setFollowRedirect(true),
    statsdClient,
    req => req.getUri.getHost.replaceAll("\\.", "-")
  )

  get("/myipaddress") { req =>
    log.info(s"Hi there ${req.path}")

    http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFuture
  }

  def main(args: Array[String]): Unit =
    new WebServer(8080)
      .addHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(self))
      .addHandler(new RequestLogHandler {
        setRequestLog(new Slf4jRequestLog)
      }).start()
}
```
## Websockets
Experimental - this is about the only functionality on this page I have not deployed to production, so use at your own risk. I've not tried to get wss to work. There's no support for in memory testing yet. Caveat emptor...

The example uses rxscala to provide an event stream. 
```sbt
libraryDependencies += "io.reactivex" %% "rxscala" % "0.26.5"
libraryDependencies +="com.github.springernature.samatra-extras" %% "samatra-extras-websockets" % "v1.9.1"
```
```scala

import java.util.Date
import java.util.concurrent.TimeUnit

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.{LogBackEnvConfiguredLogging, Logger}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.extras.websockets.WsRoutesHandler
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Html
import com.springer.samatra.websockets.WsRoutings.{WS, WSController, WriteOnly}
import rx.lang.scala.{Observable, _}

import scala.concurrent.duration.Duration
import scala.concurrent.{ExecutionContext, Future}

class WSExamples(implicit ex: ExecutionContext) extends WSController {
  private val dates: Observable[Date] = Observable.interval(Duration(1, TimeUnit.SECONDS)).map(_ => new Date())

  mount("/echo") { ws =>
    new WS {
      override def onMsg(msg: String): Unit = {
        ws.send(Future {
          s"$msg"
        })
      }
    }
  }

  mount("/hello/:name") { ws =>
    new WriteOnly {
      override def onConnect(): Unit = {
        ws.send(
          s"""
             |hello ${ws.captured("name")}")
             |hello cookie: ${ws.cookie("name")})
             |hello header: ${ws.header("name")})
             |hello path: ${ws.path})
             |hello uri: ${ws.toUri})
             |hello param: ${ws.queryStringParamValue("q")})
             |""".stripMargin)
      }
    }
  }

  mount("/time") { ws =>
    new WriteOnly {
      val subscription: Subscription = dates.subscribe(d => ws.send(d.toString))
      override def onEnd(code: Int): Unit = subscription.unsubscribe()
    }
  }
}

object MyController extends LogBackEnvConfiguredLogging with Logger {
  self =>

  implicit val ex: ExecutionContext = ExecutionContext.global

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting with WsRoutesHandler {}
      .addWsRoutes("/ws/*", new WSExamples())
      .addRoutes("/*", new Controller {
        get("/hi") { _ =>
          Html(
            """
              |<html>
              |  <head>
              |  <script language="javascript">
              |    document.addEventListener("DOMContentLoaded", function(){
              |    var ws = new WebSocket("ws://localhost:8080/ws/time");
              |    ws.onmessage = function (event) {
              |         document.getElementById("time").innerHTML = event.data;
              |    }
              |  });
              |  </script>
              |  </head>
              |  <body>
              |    <h1>The time is <span id="time"></span></h1>
              |  </body>
              |</html>""".stripMargin)
        }
      })
      .printRoutesTo(self)
    ).start()
}
```

## Unit testing a controller
Use mocks, do what you like. But do consider giving up if your controller unit tests are providing more aggravation than value. [Functional tests can be fast too.](#functionally-testing-an-application)
```sbt
libraryDependencies += "com.github.springernature.samatra-testing" %% "samatra-testing-unit" % "v1.8.2" % "test"
```
```scala

import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture
import com.springer.samatra.routing.Routings.{Controller, HttpResp, Routes}
import com.springer.samatra.routing.StandardResponses.Implicits.fromString
import com.springer.samatra.routing.StandardResponses.{AddCookie, StringResp, WithCookies, WithHeaders}
import com.springer.samatra.testing.unit.ControllerTestHelpers._
import javax.servlet.http.Cookie
import org.scalatest.FunSpec
import org.scalatest.Matchers._
import org.scalatest.concurrent.ScalaFutures

import scala.concurrent.{ExecutionContext, Future}

class ExampleUnitTest extends FunSpec with ScalaFutures {

  implicit val ec : ExecutionContext = ExecutionContext.global

  val routes: Routes = new Controller {

    get("/hello/:name") { req =>
      Future {
        WithCookies(Seq(AddCookie("cookie", req.cookie("cookie").get))) {
          WithHeaders("a" -> "b") {
            req.captured("name")
          }
        }
      }
    }
  }

  it("is possible to match on the case classes returned from the route") {
    val result: HttpResp = unwrapFutureResp(routes.get("/hello/sam", cookies = Seq(new Cookie("cookie", "expectedValue"))))
    result shouldBe
      WithCookies(Seq(AddCookie("cookie", "expectedValue"))) {
        WithHeaders("a" -> "b") {
          StringResp("sam")
        }
      }
  }

  it("is also possible to run the result of the request and look at statuscode, headers, cookies and body") {
    val result: HttpResp = routes.get("/hello/sam", cookies = Seq(new Cookie("cookie", "expectedValue")))
    val (statusCode, headers, cookies, body) = result.run()

    new String(body) shouldBe "sam"
    statusCode shouldBe 200
    headers("a") shouldBe Seq("b")
    cookies.head.getName shouldBe "cookie"

  }
}
```
## Functionally testing an application
Samatra-testing provides utilities to test any servlet and filter in memory. You can also bake in stubs for your apps dependencies, and it's super quick.
```sbt
libraryDependencies += "com.github.springernature.samatra-testing" %% "samatra-testing-asynchttp" % "v1.8.2" % "test"
```

```scala
import java.nio.ByteBuffer

import com.springer.samatra.extras.core.ApplicationError
import javax.servlet._
import javax.servlet.http.HttpServletResponse
import com.springer.samatra.routing.FutureResponses.fromFutureWithTimeout
import com.springer.samatra.routing.Routings.{Controller, Routes}
import com.springer.samatra.routing.StandardResponses.Halt
import com.springer.samatra.routing.StandardResponses.Implicits._
import com.springer.samatra.testing.asynchttp.{InMemoryBackend, ServerConfig}
import org.asynchttpclient.AsyncHttpClient
import org.scalatest.FunSpec
import org.scalatest.Matchers._
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, StatusCode, ensureOk}
import com.springer.samatra.extras.core.jetty.JettySpecificResponses.fromByteBuffer

import scala.concurrent.ExecutionContext

class ExampleFunctionalTest extends FunSpec with InMemoryBackend {

  implicit val ec: ExecutionContext = ExecutionContext.global

  class ProxyExampleController(httpClient: => AsyncHttpClient, baseUrl: String) extends Controller {
    get("/proxy/(.*)".r) { req =>
      fromFutureWithTimeout(2000, {
        val request = httpClient.prepareGet(s"$baseUrl/${req.captured(0)}").execute(ensureOk).toFutureEither
        for {
          proxy <- request
        } yield {
          proxy.map(_.getResponseBodyAsByteBuffer)
        } match {
          case Right(bb: ByteBuffer) => fromByteBuffer(bb)
          case Left(StatusCode(code)) => Halt(code)
          case Left(err) => Halt(500, Some(ApplicationError(err)))
        }
      })
    }
  }

  lazy val http: AsyncHttpClient = client(new ServerConfig {
    mount("/*", new Filter {
      override def init(filterConfig: FilterConfig): Unit = ()
      override def destroy(): Unit = ()
      override def doFilter(request: ServletRequest, response: ServletResponse, chain: FilterChain): Unit = {
        response.asInstanceOf[HttpServletResponse].addHeader("X-Served-By", "samatra")
        chain.doFilter(request, response)
      }
    })
    mount("/*", Routes(new ProxyExampleController(http, "")))
    mount("/hello/*", Routes(new Controller {
      get("/yo") { _ =>
        "Result"
      }
    }))
  })

  it("should proxy") {
    val result = http.prepareGet("/proxy/hello/yo").execute().get
    result.getStatusCode shouldBe 200
    result.getHeader("X-Served-By") shouldBe "samatra"
    result.getResponseBody shouldBe "Result"
  }
}
``` 

## In memory wiremock
Sometime it's convenient to [wiremock](http://wiremock.org/) your dependencies - but without the need to spin up a server.
```sbt
libraryDependencies += "com.github.springernature.samatra-testing" %% "samatra-testing-wiremock" % "v1.8.2" % "test"
```

```scala
import java.nio.ByteBuffer

import com.github.tomakehurst.wiremock.client.WireMock
import com.github.tomakehurst.wiremock.client.WireMock.{aResponse, urlEqualTo}
import com.springer.samatra.extras.core.ApplicationError
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, StatusCode, ensureOk}
import com.springer.samatra.extras.core.jetty.JettySpecificResponses.fromByteBuffer
import com.springer.samatra.routing.FutureResponses.fromFutureWithTimeout
import com.springer.samatra.routing.Routings.{Controller, Routes}
import com.springer.samatra.routing.StandardResponses.Halt
import com.springer.samatra.testing.asynchttp.{InMemoryBackend, ServerConfig}
import com.springer.samatra.testing.wiremock.WiremockHelper
import org.asynchttpclient.AsyncHttpClient
import org.scalatest.FunSpec
import org.scalatest.Matchers._

import scala.concurrent.ExecutionContext

class WiremockTest extends FunSpec {

  implicit val ec: ExecutionContext = ExecutionContext.global

  class ProxyExampleController(httpClient: => AsyncHttpClient, baseUrl: String) extends Controller {
    get("/proxy/(.*)".r) { req =>
      fromFutureWithTimeout(2000, {
        val request = httpClient.prepareGet(s"$baseUrl/${req.captured(0)}").execute(ensureOk).toFutureEither
        for {
          proxy <- request
        } yield {
          proxy.map(_.getResponseBodyAsByteBuffer)
        } match {
          case Right(bb: ByteBuffer) => fromByteBuffer(bb)
          case Left(StatusCode(code)) => Halt(code)
          case Left(err) => Halt(500, Some(ApplicationError(err)))
        }
      })
    }
  }

  lazy val wm: WiremockHelper = new WiremockHelper(wmContextPath = "/wm/*", otherConfig = new ServerConfig {
    mount("/*", Routes(new ProxyExampleController(wm.http, "/wm")))
  }) with InMemoryBackend

  it("should proxy") {
    wm.wireMock.register(
      WireMock.get(urlEqualTo("/wm/hello/yo"))
        .willReturn(aResponse()
          .withStatus(200)
          .withBody("hello")
        )
    )

    val result = wm.http.prepareGet("/proxy/hello/yo").execute().get
    result.getStatusCode shouldBe 200
    result.getResponseBody shouldBe "hello"
  }
}

```
## In memory htmlunitdriver
There's also support for running web driver tests using htmlunit's driver:
```sbt
libraryDependencies += "com.github.springernature.samatra-testing" %% "samatra-testing-htmlunitdriver" % "v1.8.2" % "test"
```

```scala

import com.springer.samatra.routing.Routings.{Controller, Routes}
import com.springer.samatra.testing.asynchttp.{InMemoryBackend, ServerConfig}
import com.springer.samatra.testing.webdriver.HtmlUnitHelper.SamatraHtmlDriverWrapper
import org.asynchttpclient.AsyncHttpClient
import org.openqa.selenium.WebDriver
import org.scalatest.FunSpec
import org.scalatest.Matchers._

import com.springer.samatra.routing.StandardResponses.Implicits.fromString

class HtmlUnitTest extends FunSpec with InMemoryBackend {

  it("should be able to get a page") {
    val http: AsyncHttpClient = client(new ServerConfig {
      mount("/home/*", Routes(new Controller {
        get("/Hello") { req =>
          s"""<html>
             |<head>
             |  <title>${req.queryStringParamValue("title")}</title>
             |</head>
             |</html>""".stripMargin
        }
      }))
    })

    val driver: WebDriver = http.driver

    driver.get("/home/Hello?title=Hi%20Sam")
    driver.getTitle shouldBe "Hi Sam"
  }
}
```

## Jetty specific stuff
Not really Samatra - more a reminder to myself of the how to wrangle jetty to do as I command.
### Static resources
```scala
import com.springer.samatra.extras.core.jetty.WebServer
import org.eclipse.jetty.server._
import org.eclipse.jetty.server.handler.{ContextHandler, RequestLogHandler, ResourceHandler}

object MyController {

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new ContextHandler("/files/") {
      setHandler(new ResourceHandler() {
        setResourceBase(".")
        setEtags(true)
        setCacheControl("public, max-age=3600, must-revalidate")
      })
    })
    .addHandler(new RequestLogHandler {
      setRequestLog(new Slf4jRequestLog)
    })
    .start()
}
```
### Error pages
There are 4 different ways an error can be signalled to Jetty; the only way I know to provide a catch page for all of these is to register an ErrorPage like this:
```scala

import java.io.Writer

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.Logger
import com.springer.samatra.extras.routeprinting.RoutePrinting
import javax.servlet.http.HttpServletRequest
import com.springer.samatra.routing.FutureResponses.Implicits._
import com.springer.samatra.routing.Request
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Halt
import org.eclipse.jetty.server.handler.ErrorHandler
import scala.concurrent.Future

object MyController extends Controller with Logger {
  self =>

  class LogErrors extends ErrorHandler {
    override def writeErrorPage(request: HttpServletRequest, writer: Writer, code: Int, message: String, showStacks: Boolean): Unit = {
      val uri = Request(request).toUri

      if (code >= 500)
        self.log.error(s"Application error: version uri [$uri]", Option(request.getAttribute("javax.servlet.error.exception")).map(_.asInstanceOf[Exception]))

      //write custom error page to writer if required
      super.writeErrorPage(request, writer, code, message, showStacks)
    }
  }

  get("/exception") { _ =>
    throw new RuntimeException
  }

  get("/future-failure") { _ =>
    Future.failed(new RuntimeException)
  }

  get("/halt") { _ =>
    Halt(500, Some(new RuntimeException))
  }

  get("/future-halt") { _ =>
    Future.successful(Halt(500, Some(new RuntimeException)))
  }
  
  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(self)
    )
    .addErrorHandler(new LogErrors)
    .start()
}
```
### Gzip
You can use MetricsHandlers#gzipAndWebMetrics and MetricsHandlers#gzipWebAndRouteMetrics to wrap your WebappContextHandler with gzipping and metrics. Here's what it does:

```scala
import java.nio.file.Paths

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.Logger
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromFile
import org.eclipse.jetty.server.handler.gzip.GzipHandler

object MyController extends Controller with Logger {
  self =>

  get("/gzipped") { _ =>
    Paths.get("src/main/resources/logback.xml")
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new GzipHandler() {
      //defaults to *MS6.0* - and therefore adds Vary: user-agent header unless you clear this - which is probably not what you want
      setExcludedAgentPatterns()

      setHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(self)
      )
    })
    .start()
}
```
### Https
The example below uses a self-signed certificate generated like this:
```bash
keytool -genkey -alias sitename -keyalg RSA -keystore keystore.jks -keysize 2048
```
```scala
import java.nio.file.Paths

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.Logger
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromFile
import org.eclipse.jetty.server._
import org.eclipse.jetty.util.ssl.SslContextFactory

object MyController extends Controller with Logger {
  self =>

  get("/self-signed") { _ =>
    Paths.get("src/main/resources/logback.xml")
  }

  def addSslConnector(server: Server): Unit = {
    val sslConnector = new ServerConnector(server,
      new SslConnectionFactory(new SslContextFactory() {
        setKeyStorePath(MyController.getClass.getResource("/keystore.jks").toExternalForm)
        setKeyStorePassword("abcdefg")
        setKeyManagerPassword("abcdefg")
      }, "http/1.1"),
      new HttpConnectionFactory(new HttpConfiguration() {
        addCustomizer(new SecureRequestCustomizer())
      }))

    sslConnector.setPort(8043)
    
    server.setConnectors(Array(sslConnector))
  }

  def main(args: Array[String]): Unit = new WebServer(8080, configureServer = addSslConnector)
    .addHandler(
      new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", MyController)
        .printRoutesTo(self)
    )
    .start()
}
```
### Basic Auth
```scala
import java.nio.file.Paths

import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.Logger
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromFile
import org.eclipse.jetty.security._
import org.eclipse.jetty.security.authentication.BasicAuthenticator
import org.eclipse.jetty.util.security.{Constraint, Credential}

object MyController extends Controller with Logger {
  self =>

  get("/secret") { _ =>
    Paths.get("src/main/resources/logback.xml")
  }

  private def basicAuth(username: String, password: String, realm: String): ConstraintSecurityHandler = new ConstraintSecurityHandler {
    setAuthenticator(new BasicAuthenticator())
    setRealmName(realm)
    addConstraintMapping(new ConstraintMapping {
      setConstraint(new Constraint {
        setName(Constraint.__BASIC_AUTH)
        setRoles(Array[String]("user"))
        setAuthenticate(true)
      })
      setPathSpec("/*")
    })
    setLoginService(new HashLoginService() {
      setUserStore(new UserStore() {
        addUser(username, Credential.getCredential(password), Array("user"))
      })
    })
  }
  
  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(
      new WebappContextHandler with RoutePrinting {
        setSecurityHandler(basicAuth("Sam", "pa55w0rd", "myrealm"))
        addRoutes("/*", MyController)
        printRoutesTo(self)
      }
    )
    .start()
}
```
### Http2
If you are letting someone else terminate your TLS connection (e.g. CDN, haproxy) then configuring http2 is pretty simple. If you're doing that yourself via jetty, then there are [hoops through which you must jump](http://www.eclipse.org/jetty/documentation/current/alpn-chapter.html). Browsers won't initiate http2 over an insecure connection, but you can test with curl. I've also not dug into how you would use PUSH, although you can easily add the [PushFilter](http://www.eclipse.org/jetty/documentation/current/http2-configuring-push.html)

```sbt
libraryDependencies += "org.eclipse.jetty.http2" % "http2-server" % "9.4.7.v20170914"
```

```scala
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Implicits.fromString
import org.eclipse.jetty.http2.server.HTTP2CServerConnectionFactory
import org.eclipse.jetty.server.{HttpConfiguration, _}
import org.eclipse.jetty.servlets.PushCacheFilter

object MyController extends Controller {

  get("/http2") { _ =>
    "HTTP2!"
  }

  def configureConnector(sc: ServerConnector): Unit = {
    sc.addConnectionFactory(new HTTP2CServerConnectionFactory(new HttpConfiguration))
  }

  def main(args: Array[String]): Unit = new WebServer(8080, configureConnector)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addFilter(new PushCacheFilter(), "/*")
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    )
    .start()
}
```
```bash
curl --http2 -v localhost:8080/http2 
*   Trying 127.0.0.1...
* Connected to localhost (127.0.0.1) port 8080 (#0)
> GET /http2 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.46.0
> Accept: */*
> Connection: Upgrade, HTTP2-Settings
> Upgrade: h2c
> HTTP2-Settings: AAMAAABkAAQAAP__
> 
< HTTP/1.1 101 Switching Protocols
* Received 101
* Using HTTP2, server supports multi-use
* Connection state changed (HTTP/2 confirmed)
* TCP_NODELAY set
* Copying HTTP/2 data in stream buffer to connection buffer after upgrade: len=0
< HTTP/2.0 200
< server:Jetty(9.4.7.v20170914)
< date:Tue, 05 Dec 2017 09:59:37 GMT
< content-type:text/plain
< 
* Connection #0 to host localhost left intact
HTTP2!%
```
