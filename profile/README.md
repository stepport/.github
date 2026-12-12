# StepPort

**Reusable Gherkin steps for testing how microservices interact.**

StepPort is an open-source initiative to simplify component testing
for microservices through reusable Gherkin steps, configurable
integrations and extensible testing capabilities.

## Why StepPort?

Teams often implement the same testing infrastructure across
multiple microservices, repeatedly writing step definitions to
send HTTP requests, mock dependencies, manage test data and
verify interactions.

StepPort aims to standardize these capabilities, allowing
developers to focus on describing the behavior of their services
while reducing repetitive testing code.

## What testing with StepPort looks like

```gherkin
Feature: Payment authorization

  Scenario: The bank declines a payment

    Given the HTTP mock "bank-authorization" returns "bank/declined.json"

    When I send an HTTP request to "create-payment" using "payments/card.json"

    Then the HTTP response field "$.status" should equal "DECLINED"

    And the HTTP mock "bank-authorization" should have been called once
```

This example illustrates the proposed syntax.

## Design principles

- **Reusability** — Share common step definitions across projects.
- **Modularity** — Enable only the integrations your project needs.
- **Extensibility** — Create custom steps, extensions and matchers.
- **Readability** — Keep scenarios expressive and maintainable.
- **Consistency** — Standardize testing practices across services.
- **Interoperability** — Test services written in any programming language.

## Planned capabilities

- Reusable Gherkin step definitions
- HTTP request and response testing
- HTTP dependency mocking with WireMock
- Dynamic fixtures and placeholders
- Scenario-scoped context
- Structural assertions and custom matchers
- Database integrations
- Messaging integrations
- Eventual consistency assertions
- Containerized testing environments
- Custom extensions

## Implementations

Our first implementation targets Go using
[Godog](https://github.com/cucumber/godog), the official
Cucumber implementation for Go.

The service under test can be written in any programming language.

## Project status

🚧 **Early development**

StepPort is currently in its design and development phase.
APIs, configuration formats and step definitions may evolve
before the first stable release.

## Community

We welcome ideas, feedback and contributions from developers
who share our interest in making component testing simpler,
more consistent and more maintainable.

---

**StepPort** · Open-source tools for component testing.
