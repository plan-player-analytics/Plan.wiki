![Plan Header](https://puu.sh/AXSg7/5f2f78c06c.jpg)

# Project Architecture (How the plugin is put together)

This page attempts to help new developers start contributing to Plan.

It does not go over the build tool & commands for building as those are detailed in [[Project Setup]].

Page version: **5.0 build 263** [Commit](https://github.com/plan-player-analytics/Plan/commit/f061d4007990be811f2bf622abe23da815d3a1fb)

### Table of contents

- Java
  - Modules & Dependencies between modules
  - Dagger & Dependency injection
  - Structure outline of `common`-module
  - About Platform APIs
- Web dev
  - Technology stack
  - Template-like html
  - Static Resources

# Modules & Dependencies between modules

Module | Role
-- | --
`api` | Contains code for [public API](https://github.com/plan-player-analytics/Plan/wiki/APIv5) interface classes
`extensions` | Contains built-in extensions that use DataExtension API (in public API)
`common` | Main package for everything
`bukkit`, `bungee`, `sponge`, `velocity` | Platform specific modules
`plugin` | Creates a single jar out of the modules

Most of the time work is done in `common` module as platforms are abstracted away.

## Build order

`api` -> `extensions` -> `common` -> `bukkit`, `bungee`, `sponge`, `velocity` -> `plugin`

From the build order, the dependencies between the modules should be apparent.

# Dagger & Dependency Injection

Dagger (https://dagger.dev/) is used extensively around the project.
It was used as a remedy to reduce static usage. (*See decisions here [Refactor plugin to use static getters](https://github.com/plan-player-analytics/Plan/wiki/Architectural-Decision-Records#411---417-3rd-dec-2017---2nd-march-2018) and [Dependency Injection: Dagger](https://github.com/plan-player-analytics/Plan/wiki/Architectural-Decision-Records#450-11-august-2018---27-october-2018)*)

`@Singleton` annotations are used to tell Dagger that only a single instance should exist per initialized Component (So that each `PlanSystem` only has one `DatabaseSystem` instead of returning a new one every time the database is needed.)

`@Inject` annotations are used in Constructors to tell Dagger to resolve the dependencies for constructing a new instance of this class.

Note that the Inject constructors allow Injecting an instance of the class the constructor is in to another object:
```
public class Foo {
    @Inject
    public Foo() {}
}

public class Bar {
    @Inject
    public Bar(Foo foo) {}
}
```
This is the main mechanism used for instantiating different system level objects, more about those below.

# Structure outline of `common`-module

## Lifetime

The process begins in a platform specific module by creating a new Dagger `Component` that resolves all dependencies for `PlanSystem`.

- When the plugin is enabled by the platform it is running on `PlanSystem#enable` is called, which will lead to all subsystems getting started in a specific order.
- When the platform is shutting down and the plugin is disabled `PlanSystem#disable` is called, which stops all extra threads and closes resources the plugin is using.
- When the plugin is reloaded with `plan reload` command by user, first the plugin is disabled and then enabled. A new Dagger component is created in the process, so `PlanSystem` instance is new each time the process enables.

## Package structure

> Packages were restructured during 5.0 update and some classes might still be in *odd* locations (`TaskSystem` for example).

Below are *packages* that are in package `common/src/java/com.djrapitops.plan`

Package | Role
-- | --
`api` | Plan API v4. Deprecated.
`capability` | Capability Service implementation (APIv5)
`commands` | Implementation for commands (`plan`, `planbungee`/`planvelocity`)
`data` | Contains deprecated APIv4 data classes.
`delivery` | Output related packages
`delivery.domain` | Data objects related to delivering web content & doing analysis
`delivery.export` | Export System and its utilities, for exporting html and json files
`delivery.formatting` | Formatting utilities (some use settings)
`delivery.rendering` | Utilities for parsing html and json
`delivery.webserver` | WebServer implementation & Request resolving
`exceptions` | Exceptions used around the plugin
`extension` | Implementation for DataExtension API (APIv5)
`gathering` | Input related packages
`gathering.afk` | AFK Tracking
`gathering.cache` | Caches for gathered data like Sessions
`gathering.domain` | Data objects related to gathered data
`gathering.importing` | Import system
`gathering.listeners` | Basis for event listeners (mostly platform based)
`gathering.timed` | Timed tasks related to data gathering
`identification` | Identification of current server and UUID utilities
`modules` | Dagger related dependency resolution classes
`processing` | Extra execution service for async processing
`query` | Implementation for Query API (APIv5)
`settings` | Everything that user can configure (Config, Locale, Theme)
`storage` | Database & resource (file/jar) management
`storage.database.queries | SQL queries for the database
`storage.database.transactions` | Transactions for the database
`utilities` | Bunch of random utilities
`version` | System that checks for new version

# About Platform APIs

*Under construction*