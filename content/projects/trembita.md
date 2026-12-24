---
title: "Trembita"
description: "Archived Scala functional data-pipelining library (Cats & Shapeless) with Spark, Akka Streams, Cassandra, Phantom, Infinispan, and Java 8 Streams integrations."
projectId: "trembita"
lastmod: 2026-12-24
---

Built solo by Vitalii Honta early in his career and published under his university’s `itkpi` GitHub organization. Now archived and kept here for reference.

Trembita centers on a lazy `DataPipelineT[F, A, E]` kernel built with Cats and Shapeless, letting a single functional pipeline switch execution engines mid-flight (`Sequential`, `Parallel`, Apache Spark RDD/SQL/DStreams, Akka Streams, Java 8 Streams) while supporting a typesafe Query DSL, purely functional FSM transformations, Cassandra/Phantom connectors, one-line Infinispan caching, and SLF4J/Log4j logging. Several of its ideas were inspired by Typelevel Frameless, LINQ, Apache Flink, and Scala Spores, and its Query DSL later inspired [ScalaQL](/projects/scala-ql/).

## Cross-engine execution, async `mapM` on Spark, and logging

A pipeline can start from a local collection, move onto Apache Spark with `.to[Spark]` (using a macro that rewrites `ExecutionContext` references into `@transient lazy val` holders for serializable async `mapM`), change effect types with `.mapK`, and drop back to local `.to[Parallel]` with integrated SLF4J/Log4j logging:

```scala
import cats.effect.IO
import trembita._
import trembita.spark._

val pipeline =
  Input
    .sequentialF[SerializableFuture, Seq]
    .create(SerializableFuture.pure(Seq(1, 2, 3, 20, 40, 60)))
    .to[Spark] // executed on Spark cluster
    .map(_ + 1)
    .mapM { i =>
      val n = SerializableFuture.start(i + 1)(cachedThreadPool)
      val b = SerializableFuture.start((1 + 2) * 3)
      n.bind(nx => b.where(nx > _).fmap(_ + nx)).attempt
    }
    .mapK(serializableFutureToIO)
    .map(_.getOrElse(-100500))
    .mapM(i => IO(scala.util.Random.nextInt(10) + i))
    .to[Parallel] // switched back to local parallel execution
    .info(i => s"parallel debug: $i") // SLF4J / Log4j logging module
    .map(_ + 1)
```

## Typesafe Query DSL (Collections, Spark RDD, and Spark DStreams)

Using Shapeless singleton types, Trembita provides a compile-time checked SQL-like DSL (`where`, `groupBy`, `aggregate`, `having`, `.compile.as[CaseClass]`) that runs over local pipelines, Spark RDDs, or Spark Streaming DStreams. This Query DSL later became the direct inspiration for [ScalaQL](/projects/scala-ql/), which evolved the idea into a standalone cross-built Scala 2 & 3 query library:

```scala
import trembita._
import trembita.ql._
import trembita.spark._
import shapeless.syntax.singleton._

val numbers: DataPipelineT[IO, Long, Spark] =
  Input.sequentialF[IO, Seq].create(IO(1L to 2000L)).to[Spark]

val report = numbers
  .where(_ > 5)
  .groupBy(
    expr[Long](_ % 2 == 0) as "divisible by 2",
    expr[Long](_ % 3 == 0) as "divisible by 3",
    expr[Long](_ % 4) as "reminder of 4",
    expr[Long](_.toString.length) as "length"
  )
  .aggregate(
    expr[Long](n => (n * n).toDouble) agg avg as "square",
    col[Long] agg count as "count",
    expr[Long](n => n * n * n * n) agg sum as "^4",
    expr[Long](_.toDouble) agg stdev as "STDEV"
  )
  .having(agg[Long]("count")(_ > 7))
  .compile
  .as[NumbersReport]

val rows: IO[Array[NumbersReport]] = report.into(Output.array).run
```

## Purely functional stateful FSM

Stateful stream and dataset transformations are expressed as pure finite state machines (`fsm` on local/Akka Streams, `fsmByKey` on Spark Datasets via `mapWithState`):

```scala
import trembita._
import trembita.fsm._
import trembita.spark._

sealed trait DoorState extends Serializable
case object Opened extends DoorState
case object Closed extends DoorState

val withDoorState =
  pipeline
    .fsmByKey[Int, DoorState, Map[DoorState, Int], Int](getKey = _ % 4)(
      initial = InitialState.pure(FSM.State(Opened, Map.empty))
    )(
      _.when(Opened) {
        case i if i % 2 == 0 =>
          _.goto(Closed).modify(_.modify(Opened, default = 1)(_ + 1)).push(_.apply(Opened) + i)
        case i if i % 4 == 0 =>
          _.stay.push(i * 2)
      }.when(Closed) {
        case i if i % 3 == 0 =>
          _.goto(Opened).modify(_.modify(Closed, default = 1)(_ + 1)).spam(_.apply(Closed) to 10)
        case i if i % 2 == 0 =>
          _.stay.push(_.values.sum)
      }.whenUndefined { _ =>
        _.goto(Closed).change(Map.empty).dontPush
      }
    )
```

## Akka Streams, Infinispan caching, Cassandra/Phantom, Java 8 Streams & seamless bridges

Dedicated integration modules cover Akka Streams (including direct `mapRepr` access and seamless `akkaToSpark` / `sparkToAkka` bridges), one-line Infinispan caching (`.cached`), Java 8 Streams (`Input.jstream`), and Cassandra / Phantom DSL connectors:

```scala
import akka.stream.scaladsl._
import cats.effect.IO
import trembita._
import trembita.akka_streams._
import trembita.caching._
import trembita.cassandra._
import trembita.jstreams._
import trembita.seamless.akka_infinispan._

// Akka Streams + one-line Infinispan caching
val cachedStream =
  Input.fromSourceF[IO](Source(1 to 20))
    .map(_ + 1)
    .cached("numbers") // backed by InfinispanAkkaCaching

// Cassandra (or Phantom DSL) input into any Trembita pipeline
val users =
  Input.cassandraTableSync[IO].fromRows(session, statement)(row => row.getString("email"))

// Java 8 Streams (Sequential or Parallel)
val squares: Vector[Int] =
  Input.jstream[StreamType.Sequential].create(Seq(1, 2, 3))
    .map(i => i * i)
    .into(Output.vector)
    .run
```

The repository, ScalaUA 2018 talk, and introductory Medium post remain available below.
