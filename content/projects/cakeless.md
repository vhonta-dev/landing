---
title: "Cakeless"
description: "Archived Scala compile-time macro dependency injection library wiring cake traits, constructors, tagged types, and lifecycle hooks into ZIO and ZManaged."
projectId: "cakeless"
lastmod: 2026-12-24
---

Built solo by Vitalii Honta and published under his university’s `itkpi` GitHub organization. Now archived and kept here for reference.

Cakeless uses `scala-reflect` macros to resolve dependency graphs and detect cycles or name collisions at compile time, avoiding runtime reflection. It supports mixing cake-pattern traits with primary or alternative constructor injection (`injectPrimary`, `inject[_1.._N]`), tagged types (`supertagged`), `@wired` disambiguation hints, Scala implicits, `excludeZEnv` for built-in ZIO environment services, and composable effectful `Lifecycle` hooks (`preStart` and `postStart`). Target environments are abstracted via `ZEnvLike`, supporting `ZIO`, `ZManaged`, and custom `Z[-R, +E, +A]` effects.

The repository and ScalaUA 2019 talk remain available below.
