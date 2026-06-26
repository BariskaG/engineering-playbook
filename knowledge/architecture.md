# Architecture & System Design Index

> **Purpose**: Map of architectural patterns and leadership principles.
> **Last Updated**: 2023-10-27
> **Maintained By**: Owner

## Purpose
To provide a framework for designing scalable, maintainable, and robust enterprise systems while transitioning into Tech Lead and Architect roles.

## Key Concepts
- **Distributed Systems**: Consistency (CAP), Availability, Partition Tolerance.
- **Microservices**: Service boundaries, API Gateways, Service Discovery.
- **Domain-Driven Design (DDD)**: Bounded Contexts, Aggregates, Ubiquitous Language.
- **Event-Driven Architecture**: Pub/Sub, Event Sourcing, CQRS.
- **Cloud Design Patterns**: Circuit Breaker, Bulkhead, Sidecar, Strangler Fig.

## Related Technologies
- **Communication**: gRPC, REST, GraphQL, SignalR.
- **Messaging**: Azure Service Bus, RabbitMQ, Kafka.
- **Observability**: OpenTelemetry, Prometheus, Grafana, Jaeger.

## Learning Order
1.  Solidify SOLID and Clean Architecture principles.
2.  Master DDD concepts and Bounded Context identification.
3.  Implement Event-Driven patterns (CQRS/Event Sourcing).
4.  Apply Cloud Design Patterns for resilience.
5.  Develop Platform Engineering and IDP strategies.

## Recommended Official Documentation
- [Microsoft Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- [The Twelve-Factor App](https://12factor.net/)

## Notes
- Always prefer "Asynchronous-first" for cross-service communication unless real-time consistency is a hard requirement.
- Focus on "Modular Monolith" before jumping to full Microservices.
