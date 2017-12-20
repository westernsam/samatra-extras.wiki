Samatra does not wish to be dogmatic. If you find value in using any code then use it as you wish with our blessing. These following are patterns we've found useful. If you have others we'd love to hear them. 

### Use Either to propagate errors
We've followed the pattern described [here](https://typelevel.org/cats/datatypes/either.html#solution-2-adts-all-the-way-down) for error propagation. Either's are nice, but I like stack traces too, so the PrintStackTrace trait exists so that your Error types can wrap exceptions from the edges of your system and print stack traces in logs. Don't forget to include an [error page handler to log errors](Samatra-Cookbook#error-pages). What's nice about this is the separation of happy and sad cases at the end of your controller; it's like a DSL for translating errors into Http error codes. We recommend scalacOptions += "-Xfatal-warnings" so the match warnings become compiler errors. Failing to consider an error then stops compilation. Enough talk, let's see the code:
```scala
import com.springer.samatra.extras._
import com.springer.samatra.extras.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, StatusCode, ensureOk, ensureOkBodyAsString}
import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Halt
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClient, DefaultAsyncHttpClientConfig, Response}

import scala.concurrent.{ExecutionContext, Future}

sealed trait IpAddressError
case object IpAddressNotFound extends IpAddressError
case class IpAddressFatalError(exception: Throwable) extends PrintStackTrace with IpAddressError
class IpAddressRepo(http: AsyncHttpClient)(implicit ex: ExecutionContext) {
  def whatsMyIp: Future[Either[IpAddressError, String]] = {
    def ipFromJson(json: String): String = json.substring(json.indexOf(""""origin": """") + 11, json.lastIndexOf('"'))

    http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFutureEither.map(_.map(ipFromJson)).map(
      _.left.map {
        case StatusCode(404) => IpAddressNotFound
        case err => IpAddressFatalError(err)
      }
    )
  }
}

sealed trait WhoIsError
case class WhoIsFatal(exception: Throwable) extends PrintStackTrace with WhoIsError
class WhoIs(http: AsyncHttpClient)(implicit ex: ExecutionContext) {

  def whoIs(ip: String): Future[Either[WhoIsError, Response]] =
    http.prepareGet(s"https://www.whois.com/whois/$ip").execute(ensureOk).toFutureEither.map(
      _.left.map(err => WhoIsFatal(err)))
}

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  val http: AsyncHttpClient = new DefaultAsyncHttpClient(new DefaultAsyncHttpClientConfig.Builder().build())

  val ipLookup = new IpAddressRepo(http)
  val whoIs = new WhoIs(http)

  sealed trait ControllerError
  case class IpErr(ip: IpAddressError) extends ControllerError
  case class WhoIsErr(who: WhoIsError) extends ControllerError

  get("/whoami") { _ =>
    val resp = for {
      ip <- ipLookup.whatsMyIp.map(_.left.map(IpErr))
      r <- ip match {
        case Left(err) => Future.successful(Left(err))
        case Right(addr) => whoIs.whoIs(addr).map(_.left.map(WhoIsErr))
      }
    } yield r

    resp map {
      case Right(res) => fromInputStream(res.getResponseBodyAsStream)

      case Left(IpErr(IpAddressNotFound)) => Halt(404)
      case Left(IpErr(IpAddressFatalError(StatusCode(503)))) => Halt(503)
      case Left(IpErr(IpAddressFatalError(exception))) => Halt(500, Some(exception))

      case Left(WhoIsErr(WhoIsFatal(_))) => Halt(500)
    }
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    )
    .addErrorHandler(new ErrorHandler with Logger {
      override def writeErrorPage(request: HttpServletRequest, writer: Writer, code: Int, message: String, showStacks: Boolean): Unit = {
        val uri = Request(request).toUri

        if (code >= 500)
          log.error(s"Application error: version uri [$uri]", Option(request.getAttribute("javax.servlet.error.exception")).map(_.asInstanceOf[Exception]))

        super.writeErrorPage(request, writer, code, message, showStacks)
      }
    }).start()
}
```
### Use FutureEither (EitherT) to propagate errors where any left should shortcut
You may have noticed a feeling of unease with the code above. The match in the middle of the for expression (and the use of Future.success in the left case) is a bit troubling. The case here does nothing and we should be able to remove it. EitherT or a hand rolled FutureEither can come to the rescue. Note that this works in this case because we always want to short-cut the future when we receive a left. The example below uses EitherT from cats:
```sbt
libraryDependencies += "org.typelevel" %% "cats-core" % "1.0.0-RC1",
```
```scala
import java.io.Writer
import javax.servlet.http.HttpServletRequest

import cats.data.EitherT
import cats.implicits._
import com.springer.samatra.extras.{Logger, _}
import com.springer.samatra.extras.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, StatusCode, ensureOk, ensureOkBodyAsString}
import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture
import com.springer.samatra.routing.Request
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Halt
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClient, DefaultAsyncHttpClientConfig, Response}
import org.eclipse.jetty.server.handler.ErrorHandler

import scala.concurrent.{ExecutionContext, Future}

sealed trait IpAddressError
case object IpAddressNotFound extends IpAddressError
case class IpAddressFatalError(exception: Throwable) extends PrintStackTrace with IpAddressError
class IpAddressRepo(http: AsyncHttpClient)(implicit ex: ExecutionContext) {
  def whatsMyIp: Future[Either[IpAddressError, String]] = {
    def ipFromJson(json: String): String = json.substring(json.indexOf(""""origin": """") + 11, json.lastIndexOf('"'))

    http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFutureEither.map(_.map(ipFromJson)).map(
      _.left.map {
        case StatusCode(404) => IpAddressNotFound
        case err => IpAddressFatalError(err)
      }
    )
  }
}

sealed trait WhoIsError
case class WhoIsFatal(exception: Throwable) extends PrintStackTrace with WhoIsError
class WhoIs(http: AsyncHttpClient)(implicit ex: ExecutionContext) {

  def whoIs(ip: String): Future[Either[WhoIsError, Response]] =
    http.prepareGet(s"https://www.whois.com/whois/$ip").execute(ensureOk).toFutureEither.map(
      _.left.map(err => WhoIsFatal(err)))
}

object MyController extends Controller {

  implicit val ex: ExecutionContext = ExecutionContext.global

  val http: AsyncHttpClient = new DefaultAsyncHttpClient(new DefaultAsyncHttpClientConfig.Builder().build())

  val ipLookup = new IpAddressRepo(http)
  val whoIs = new WhoIs(http)

  sealed trait ControllerError
  case class IpErr(ip: IpAddressError) extends ControllerError
  case class WhoIsErr(who: WhoIsError) extends ControllerError

  get("/whoami") { _ =>
    val resp = for {
      ip <- EitherT(ipLookup.whatsMyIp).leftMap[ControllerError](IpErr)
      r <- EitherT(whoIs.whoIs(ip)).leftMap[ControllerError](WhoIsErr)
    } yield r

    resp.value map {
      case Right(res) => fromInputStream(res.getResponseBodyAsStream)

      case Left(IpErr(IpAddressNotFound)) => Halt(404)
      case Left(IpErr(IpAddressFatalError(StatusCode(503)))) => Halt(503)
      case Left(IpErr(IpAddressFatalError(exception))) => Halt(500, Some(exception))

      case Left(WhoIsErr(WhoIsFatal(_))) => Halt(500)
    }
  }

  def main(args: Array[String]): Unit = new WebServer(8080)
    .addHandler(new WebappContextHandler with RoutePrinting {}
      .addRoutes("/*", MyController)
      .printRoutesTo(System.out)
    )
    .addErrorHandler(new ErrorHandler with Logger {
      override def writeErrorPage(request: HttpServletRequest, writer: Writer, code: Int, message: String, showStacks: Boolean): Unit = {
        val uri = Request(request).toUri

        if (code >= 500)
          log.error(s"Application error: version uri [$uri]", Option(request.getAttribute("javax.servlet.error.exception")).map(_.asInstanceOf[Exception]))

        super.writeErrorPage(request, writer, code, message, showStacks)
      }
    }).start()
}
```

### Use for expressions / flatMap to define dependencies between Futures
It can be tempting to roll your whole controller into a single for expression but avoid that temptation. Use flatMap/map _only_ when you have a dependency on the result of another future and you will maximise parallelism in your code. Here's a example to show what i mean:
```scala
  get("/multiply/:i/:j") { req =>
    for {
      i <- number(req.captured("i").toInt)
      j <- number(req.captured("j").toInt) //wait for i
      dd <- number(i * 2) //wait for j
      multipled <- number(i * j) //wait for i, j, dd
    } yield s"The value of ($i * 2) = $dd. The value of $j * $i = $multipled"
  }

  private def number(i: => Int) = Future(i) //some slow but parallelizable business process
```
So prefer:
```scala 
  get("/multiply/:i/:j") { req =>
    val _i = number(req.captured("i").toInt)
    val _j = number(req.captured("j").toInt)
    val doubled = _i.map(_ * 2)

    val muliply = for {
      i <- _i
      j <- _j
    } yield i * j

    //wait for all our ducks to get into row
    for {
      i <- _i
      j <- _j
      dd <- doubled
      multipled <- muliply
    } yield s"The value of ($i * 2) = $dd. The value of $j * $i = $multipled"
  }

  private def number(i: => Int) = Future(i) //some slow but parallelizable business process
```
This is still a bit urg.. We're experimenting with [impromptu Async](https://github.com/propensive/impromptu/) which seems promising... but you now we're back to matching on our eithers... ¯\_(ツ)_/¯ You pay your money you make your choice...
```scala
  get("/whoami") { _ =>
    import impromptu.Async
    import Async._

    val myIp = Async(ipLookup.whatsMyIp.map(_.left.map(IpErr)))

    val whoIsAsync = Async.after(myIp) { implicit ev =>
      myIp() match {
        case Left(err) => Future.successful(Left(err))
        case Right(ip) => whoIs.whoIs(ip).map(_.left.map(WhoIsErr))
      }
    }

    whoIsAsync.future.map {
      case Right(res) => fromInputStream(res.getResponseBodyAsStream)

      case Left(IpErr(IpAddressNotFound)) => Halt(404)
      case Left(IpErr(IpAddressFatalError(StatusCode(503)))) => Halt(503)
      case Left(IpErr(IpAddressFatalError(exception))) => Halt(500, Some(exception))

      case Left(WhoIsErr(WhoIsFatal(_))) => Halt(500)
    }
  }
```

### View model builder pattern
