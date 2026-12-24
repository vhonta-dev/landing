---
title: "ScalaQL"
description: "Type-safe Scala 2 & 3 query DSL for collections, CSV, JSON, Excel, and HTML reports."
projectId: "scala-ql"
lastmod: 2026-12-24
---

ScalaQL is an archived, statically typed query DSL for Scala 2.12, 2.13, and Scala 3 inspired by the Query DSL originally built inside [Trembita](/projects/trembita/). Its core idea is separating a composable `Query` description from the data sources and output sinks it runs against — write a query once, then run it over in-memory collections, CSV, JSON, Excel, directories/globs, or HTTP streams, and render results to collections, ASCII tables, CSV, JSON, styled Excel workbooks, or HTML reports.

The repository is archived and no longer maintained; the documentation site stays online for reference.

## Composable queries, `show()`, and `describe()`

A `Query[From[A], B]` is a lazy description supporting SQL-style `select`, `where`, `for`-comprehensions, `deduplicate`, console table rendering (`show`), and statistical summaries (`describe`):

```scala
import scalaql._

// Filter and render as an ASCII table
select[Student]
  .where(_.age >= 18)
  .show(truncate = false)
  .run(from(students))

// Quick statistical overview of numeric and string fields
select[Student]
  .describe()
  .show(truncate = false)
  .run(from(students))
```

## Joining and aggregating across mixed file formats

Because sources are supplied at `.run(...)` time via `from(...) & from(...)`, the exact same typed query can join a CSV file against a JSON file and write the aggregated result to another format:

```scala
import java.nio.file.Paths
import io.circe.generic.auto._
import scalaql._

case class FacultyStats(faculty: String, avgGrade: Double)

val query =
  select[Student]
    .where(_.age >= 18)
    .join(select[Faculty])
    .on(_.faculty == _.name)
    .groupBy { case (_, faculty) => faculty.name }
    .aggregate { (faculty, rows) =>
      rows
        .avgBy { case (student, _) => student.grade }
        .map(avgGrade => FacultyStats(faculty, avgGrade))
    }

query
  .foreach(csv.write[FacultyStats].file(Paths.get("target/faculty_stats.csv")))
  .run(
    from(csv.read[Student].file(Paths.get("students.csv"))) &
    from(json.read[Faculty].file(Paths.get("faculties.json")))
  )
```

## SQL-style window functions

ScalaQL supports `window(...).over(_.partitionBy(...).orderBy(...))` with analytic and ranking functions directly on typed Scala case classes:

```scala
val orderStats =
  select[Order]
    .join(select[OrderDetail])
    .on(_.id == _.orderId)
    .map((OrderWithDetails.apply _).tupled)
    .window(_.avgBy(_.details.unitPrice))
    .over(
      _.partitionBy(_.order.customerId)
        .orderBy(_.order.orderDate.desc)
    )
    .map { case (data, avgUnitPrice) =>
      OrderStats(
        customerId   = data.order.customerId,
        orderDate    = data.order.orderDate,
        unitPrice    = data.details.unitPrice,
        avgUnitPrice = avgUnitPrice
      )
    }
```

## Compile-time `rollup`, `cube`, `fillna`, and `groupingSets`

In ScalaQL’s `refactor/group-by` macro suite (implemented across both Scala 2 and Scala 3 macros), SQL OLAP grouping modifiers — `.rollup`, `.cube`, `.fillna(...)`, and `.groupByGroupingSets` — are type-checked at compile time. The macros automatically compute exact subtotal key types (`Option[K]` for rolled-up keys, plain `K` when filled with `.fillna` or kept fixed in a partial rollup/cube) and project directly into target case classes via `.mapTo(...)`:

```scala
// Partial rollup & rollup with .fillna(...) — exact key types inferred by macros
val rollupQuery =
  select[Order]
    .where(_.shipCountry isIn ("Poland", "USA"))
    .groupBy(
      _.customerId.rollup.fillna("All customers"),
      _.shipCountry.rollup.fillna("All countries")
    )
    .aggregate(order => order.maxOf(_.freight) && order.avgBy(_.freight))
    .mapTo(OrderStatsRollupFillna)
    .orderBy(_.customerId, _.shipCountry)

// Multi-dimensional cube (all 2^N combinations, or mix plain & .cube keys for partial cubes)
val cubeQuery =
  select[Order]
    .where(_.shipCountry isIn ("Poland", "USA"))
    .groupBy(
      _.customerId.cube,
      _.shipCountry.cube,
      _.shipVia.cube
    )
    .aggregate(order => order.sumBy(_.freight) && order.avgBy(_.freight))
    .mapTo(OrderStatsCube)
    .orderBy(_.customerId, _.shipCountry)

// Explicit SQL GROUPING SETS verified at compile time
val groupingSetsQuery =
  select[Order]
    .where(_.shipCountry isIn ("Poland", "USA"))
    .groupByGroupingSets(_.customerId, _.shipCountry)((customerId, shipCountry) =>
      (
        (customerId, shipCountry),
        customerId,
        shipCountry,
        ()
      )
    )
    .aggregate(order => order.sumBy(_.freight) && order.avgBy(_.freight))
    .mapTo(OrderStatsGSets)
    .orderBy(_.customerId, _.shipCountry)
```

## Nested hierarchical reports (HTML & Excel)

Using `.report(...)` and composable aggregators (`&&`), ScalaQL builds nested multi-level summaries from globbed directories and renders them directly into HTML tables or styled Excel sheets:

```scala
val csvInput =
  csv
    .read[EnterpriseSurvey]
    .option(Naming.SnakeCase)
    .directory(Paths.get("annual-enterprise-survey-2020/"), globPattern = "**/*.csv")

val reportData: Query[From[EnterpriseSurvey], ByYear] =
  select[EnterpriseSurvey]
    .groupBy(_.year)
    .aggregate { (year, data) =>
      val byIndustry = data.report(_.industryNameAnzsic) { (industry, rows) =>
        (rows.sumBy(_.decimalValue) && rows.avgBy(_.decimalValue))
          .map { case (total, avg) => ByIndustry(industry, total, avg) }
      }
      (data.sumBy(_.decimalValue) && data.avgBy(_.decimalValue) && byIndustry)
        .map { case (total, avg, nested) => ByYear(year, total, avg, nested) }
    }

reportData
  .foreach(html.write[ByYear].file(Paths.get("report.html")))
  .run(from(csvInput))
```
