---
title: "Trembita"
description: "Archived Scala functional data-pipelining library (Cats & Shapeless) with Spark, Akka Streams, Cassandra, Phantom, Infinispan, and Java 8 Streams integrations."
projectId: "trembita"
lastmod: 2026-12-24
---

Built solo by Vitalii Honta early in his career and published under his university’s `itkpi` GitHub organization. Now archived and kept here for reference.

Trembita centers on a lazy sequential and parallel `DataPipeline[F, A, E]` kernel built with Cats and Shapeless, paired with a typed Query DSL, purely functional FSM transformations, and SLF4J / Log4j logging modules. Its integration modules connect Scala collections, Java 8 Streams, Cassandra, and Phantom DSL to Apache Spark (RDD, SQL, and Streaming), Akka Streams, and one-line Infinispan caching, including seamless cross-engine bridges between Akka Streams, Spark, and Infinispan.

The repository, ScalaUA 2018 talk, and introductory Medium post remain available below.
