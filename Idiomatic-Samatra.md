Samatra does not wish to be dogmatic. If you find value in using any code then use it as you wish with our blessing. These following are patterns we've found useful. If you have others we'd love to hear them. 

## Table of contents
* [Use Either to propagate errors](#use-either-to-propagate-errors)
* [Use EitherT to propagate errors, when any Left should shortcut](#use-futureeither-eithert-to-propagate-errors-where-any-left-should-shortcut)
* [Be careful to maximise parallelism](#use-for-expressions--flatmap-to-define-dependencies-between-futures)
* [Abstract asynchronous code using cats.Monad](#abstract-asynchronous-code-using-catsmonad)

### Use Either to propagate errors
We've followed the pattern described [here](https://typelevel.org/cats/datatypes/either.html#solution-2-adts-all-the-way-down) for error propagation. Either's are nice, but I like stack traces too, so the PrintStackTrace trait exists so that your Error types can wrap exceptions from the edges of your system and print stack traces in logs. Don't forget to include an [error page handler to log errors](Samatra-Cookbook#error-pages). What's nice about this is the separation of happy and sad cases at the end of your controller; it's like a DSL for translating errors into Http error codes. We recommend scalacOptions += "-Xfatal-warnings" so the match warnings become compiler errors. Failing to consider an error then stops compilation. Enough talk, let's see the code:
```scala
import java.io.Writer

import com.springer.samatra.extras.core.PrintStackTrace
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, StatusCode, ensureOk, ensureOkBodyAsString}
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.Logger
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture
import com.springer.samatra.routing.Request
import com.springer.samatra.routing.Routings.Controller
import com.springer.samatra.routing.StandardResponses.Halt
import com.springer.samatra.routing.StandardResponses.Implicits.fromInputStream
import javax.servlet.http.HttpServletRequest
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
libraryDependencies += "org.typelevel" %% "cats-core" % "1.1.0"
```
```scala
import java.io.Writer

import javax.servlet.http.HttpServletRequest
import cats.data.EitherT
import cats.implicits._
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.{ListenableFutureOps, StatusCode, ensureOk, ensureOkBodyAsString}
import com.springer.samatra.extras.core.PrintStackTrace
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.StatusCode
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.core.logging.Logger
import com.springer.samatra.extras.routeprinting.RoutePrinting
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

### Abstract asynchronous code using cats.Monad
I've not tried this in prod and I'm not even sure it's a good idea... But here's an example of testing controllers that abstracts away Future specific code, inspired by [Scala with cats]( https://underscore.io/books/scala-with-cats/)
```sbt
libraryDependencies += "org.typelevel" %% "cats-core" % "1.1.0"
libraryDependencies += "org.scalatest" %% "scalatest" % "3.0.0" % "test"
libraryDependencies += "com.github.springernature.samatra-testing" %% "samatra-testing-unit" % "v1.8.2" % "test"
```
Use future for real
```scala
import cats.Monad
import cats.syntax.functor._
import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.ensureOkBodyAsString
import com.springer.samatra.extras.core.jetty.{WebServer, WebappContextHandler}
import com.springer.samatra.extras.routeprinting.RoutePrinting
import com.springer.samatra.routing.Routings.{Controller, HttpResp}
import com.springer.samatra.routing.StandardResponses.Implicits.fromString
import org.asynchttpclient.{AsyncHttpClient, DefaultAsyncHttpClient, DefaultAsyncHttpClientConfig}

import scala.language.higherKinds

trait IpResolver[F[_]] {
  def ip: F[String]
}

class SamatraCatsExample[F[_] : Monad](ipResolver: IpResolver[F])(implicit m2http: F[HttpResp] => HttpResp) extends Controller {

  get("/ip") { _ =>
    for {
      ip <- ipResolver.ip
    } yield fromString(ip.toUpperCase)
  }
}

object SamatraCatsExample {

  import com.springer.samatra.extras.core.asynchttp.AsyncHttpHelpers.ListenableFutureOps
  import cats.instances.future._
  import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture

  import scala.concurrent.ExecutionContext.Implicits.global
  import scala.concurrent.Future

  val http: AsyncHttpClient = new DefaultAsyncHttpClient(new DefaultAsyncHttpClientConfig.Builder()
    .setFollowRedirect(true)
    .build()
  )

  class RealIpGetter(http : AsyncHttpClient) extends IpResolver[Future] {
    def ipFromJson(json: String): String = json.substring(json.indexOf(""""origin": """") + 11, json.lastIndexOf('"'))

    override def ip: Future[String] = http.prepareGet("http://httpbin.org/ip").execute(ensureOkBodyAsString).toFuture.map(ipFromJson)
  }

  def main(args: Array[String]): Unit =
    new WebServer(8080)
      .addHandler(new WebappContextHandler with RoutePrinting {}
        .addRoutes("/*", new SamatraCatsExample(new RealIpGetter(http)))
        .printRoutesTo(System.out)
      ).start()
}
```

Use Id or any other monad for test

```scala
import com.springer.samatra.routing.Routings.{HttpResp, Routes}
import com.springer.samatra.routing.StandardResponses.Halt
import org.scalatest.FunSpec
import org.scalatest.Matchers._
import org.scalatest.concurrent.ScalaFutures
import com.springer.samatra.testing.unit.ControllerTestHelpers._

class SamatraTestCatsExample extends FunSpec with ScalaFutures {

  it("should work with Id monad") {
    import cats.Id

    class FakeIpGetter extends IpResolver[Id] {
      override def ip: Id[String] = "4.3.2.1"
    }

    val controller: Routes = new SamatraCatsExample(new FakeIpGetter)
    val (status, _, _, body) = controller.get("/ip").run()

    status shouldBe 200
    new String(body) shouldBe "4.3.2.1"
  }

  it("should work with Future monad") {
    import cats.instances.future._
    import com.springer.samatra.routing.FutureResponses.Implicits.fromFuture

    import scala.concurrent.ExecutionContext.Implicits.global
    import scala.concurrent.Future

    class FakeIpGetter extends IpResolver[Future] {
      override def ip: Future[String] = Future.successful("4.3.2.1")
    }

    val controller: Routes = new SamatraCatsExample(new FakeIpGetter)
    val (status, _, _, body) = controller.get("/ip").run()

    status shouldBe 200
    new String(body) shouldBe "4.3.2.1"
  }

  it("should work with Option monad") {
    import cats.instances.option._

    class FakeIpGetter extends IpResolver[Option] {
      override def ip: Option[String] = Some("4.3.2.1")
    }

    implicit val optToHttp: Option[HttpResp] => HttpResp = _.getOrElse(Halt(404))

    val controller: Routes = new SamatraCatsExample(new FakeIpGetter)
    val (status, _, _, body) = controller.get("/ip").run()

    status shouldBe 200
    new String(body) shouldBe "4.3.2.1"
  }

}
```