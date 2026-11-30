# Architecture Overview

## Architectural style

Use a modular monolith for the control plane, with explicit boundaries between Domain, Application, Infrastructure, HTTP, Security, and Modules. This keeps deployment simple while allowing later extraction of isolated services if justified by measured scale.

## Layers

- **Domain:** entities, value objects, domain rules, and interfaces. No framework or infrastructure dependencies.
- **Application:** use cases, commands, queries, orchestration, and transaction boundaries.
- **Infrastructure:** PDO repositories, filesystem access, process adapters, web-server adapters, and external integrations.
- **HTTP:** routing, controllers, request validation, middleware, and API serialization.
- **Security:** authentication, authorization, MFA, secret storage, audit events, and rate limiting.
- **Modules:** module contracts, registry, dependency metadata, lifecycle, and compatibility checks.

## Request flow

HTTP request -> middleware -> controller -> application use case -> domain interfaces -> infrastructure implementation -> response.

Controllers must remain thin. Business rules belong in Domain/Application, not in controllers or templates.

## Database strategy

Start with MySQL 8 as the first fully tested database. Keep SQL and migrations behind a database layer so PostgreSQL can be added deliberately. Do not claim cross-database support until the full test suite runs against each supported engine.

## Web-server strategy

Use a common `WebServerAdapter` contract with independent Nginx and OpenLiteSpeed implementations. Each adapter should expose a small set of typed operations such as inspect, render configuration, validate configuration, enable/disable a site, and reload. Avoid exposing arbitrary shell commands through the API.

## Commercial modules

The MIT-licensed repository contains the open-source core and public module contracts. Proprietary modules must be separately distributed, clearly identified, and reviewed for dependency/license compatibility. Do not place closed-source code in this MIT repository and describe it as proprietary.
