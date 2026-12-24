---
title: "Cakeless"
description: "Early ZIO compile-time macro dependency injection experiment that predated ZLayer and zio-magic (now obsolete)."
projectId: "cakeless"
lastmod: 2026-12-24
---

Cakeless was an early experiment built around early ZIO before `ZLayer` and `zio-magic` existed — the library is now obsolete and archived for historical reference. It was built solo by Vitalii Honta and published under his university’s `itkpi` GitHub organization.

At the time, providing deeply nested ZIO environment traits meant writing verbose anonymous `new A with B with C { ... }` blocks by hand. Cakeless used `scala-reflect` macros to resolve the dependency graph at compile time (with cycle and name-collision checks and zero runtime reflection), wire cake traits alongside constructor-injected services, and run effectful startup hooks for `ZIO`, `ZManaged`, and custom `ZEnvLike` types.

## Tagged types, cake traits, and mixed constructor DI

Cakeless pairs naturally with zero-allocation tagged types (`supertagged`), standard cake-pattern self-types, and classes that mix cake dependencies with primary or alternative constructors:

```scala
import java.nio.file.Path
import scala.concurrent.ExecutionContext
import com.typesafe.config.{Config, ConfigException, ConfigFactory}
import supertagged._
import zio._

object types {
  object ConfigPath extends TaggedType[Path];        type ConfigPath = ConfigPath.Type
  object Props      extends TaggedType[Map[String, String]]; type Props = Props.Type
  object Token      extends TaggedType[String];      type Token = Token.Type
  object Username   extends TaggedType[String];      type Username = Username.Type
  object Password   extends TaggedType[String];      type Password = Password.Type
}
import types._

trait ExecutionContextComponent { implicit def ec: ExecutionContext }
trait FileConfigComponent       { def configPath: ConfigPath }
trait PropsComponent            { def props: Props }

trait AllComponents1 { self: FileConfigComponent =>
  def getConfigFile: IO[ConfigException, Config] =
    IO.effect(ConfigFactory.parseFile(configPath.toFile)).refineToOrDie[ConfigException]
}

trait AllComponents2 { self: ExecutionContextComponent with PropsComponent =>
  def getProp(prop: String): UIO[Option[String]] =
    ZIO.fromFuture(_ => scala.concurrent.Future(props.get(prop))).orDie
}

// Mixes cake self-types with primary & alternative constructor injection
class NestedComponent(implicit val token: Token) {
  self: AllComponents2 with ExecutionContextComponent with PropsComponent =>

  def this(username: Username, password: Password) =
    this()(Token(s"$username@$password"))

  def getConfig(config: Config)(key: String): UIO[Option[String]] =
    IO.effect(config.getString(key)).option
}
```

## Compile-time wiring, constructor selection, and `@wired`

Instead of manually mixing every transitive trait, Cakeless inspects values in lexical scope (leaving implicit search like `ExecutionContext` to `scalac`). You can pick the primary constructor via `.injectPrimary` or an alternative constructor via `.inject[_1]`, and use `@wired` to disambiguate when multiple values share a type:

```scala
import java.nio.file.Paths
import scala.concurrent.ExecutionContext.Implicits.global
import cakeless._
import cakeless.nat._
import zio._
import zio.console._
import types._

object CakelessProgram extends App {
  val propsProd: Props        = Props(Map("host" -> "4.4.4.4"))
  @wired val propsTest: Props = Props(Map("host" -> "localhost")) // disambiguates Props

  val configPathProd: ConfigPath = ConfigPath(Paths.get("./application.conf"))
  val username: Username         = Username("vitaliihonta")
  val password: Password         = Password("password")

  val url: ZIO[NestedComponent with AllComponents2 with AllComponents1, IllegalArgumentException, String] =
    for {
      config <- ZIO.accessM[AllComponents1](_.getConfigFile)
                  .mapError(e => new IllegalArgumentException("Config missing", e))
      c2     <- ZIO.environment[NestedComponent with AllComponents2]
      port   <- c2.getConfig(config)("http.port").map(_.getOrElse(80))
      host   <- c2.getProp("host").someOrFail(new IllegalArgumentException("host not found"))
    } yield s"$host:$port?token=${c2.token}"

  def run(args: List[String]): ZIO[ZEnv, Nothing, Int] = {
    // Wire using alternative constructor #1 (or `.injectPrimary.wire` with an implicit Token)
    val wired: IO[IllegalArgumentException, String] = url.inject[_1].wire
    wired.catchAll(e => ZIO.succeed(e.getMessage)).flatMap(putStrLn) *> ZIO.succeed(0)
  }
}
```

## Effectful `Lifecycle` hooks, `excludeZEnv`, and `ZManaged`

Cakeless also supports composable `Lifecycle.preStart` / `Lifecycle.postStart` effects (chained with `&&`), `excludeZEnv` so built-in ZIO services like `Console` remain provided by `zio.App`, and the exact same wiring macro for `ZManaged` (or any custom `ZEnvLike` effect):

```scala
import cakeless._
import zio._
import zio.console._

val comp1: ZIO[Console, ConfigException, Config] =
  ZIO
    .accessM[AllComponents1](_.getConfigFile)
    .tap(c => putStrLn(c.toString))
    .injectPrimary
    .withLifecycle(
      Lifecycle.preStart(putStrLn("Component 1 preStart")) &&
      Lifecycle.postStart(putStrLn("Component 1 started!"))
    )
    .excludeZEnv[Console]
    .wire

// Same API works on ZManaged via ZEnvLike
val managedProgram: ZManaged[Console with Random, ConfigException, Unit] =
  databaseManaged.flatMap { database =>
    ZManaged
      .fromEffect(selectionIO)
      .injectPrimary
      .withLifecycle {
        Lifecycle.postStart { comp: DbComponent =>
          (putStrLn("Opening DB connection...") *> comp.db.openConnection())
            .retry(Schedule.recurs(10))
            .orDie
        }
      }
      .excludeZEnv[Console with Random]
      .wire
  }
```

The repository and ScalaUA 2019 talk remain available below.
