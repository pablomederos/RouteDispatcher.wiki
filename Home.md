Overview
========

*   [README](https://github.com/pablomederos/RouteDispatcher/blob/4693436e/README.md)

RouteDispatcher is a lightweight .NET library that implements the mediator pattern, providing a clean way to decouple request handling from request sources. This document introduces the core concepts, architecture, and capabilities of RouteDispatcher to help developers understand its purpose and functionality. For detailed information about specific components, refer to the corresponding pages in this wiki.

Purpose and Scope
-----------------

RouteDispatcher facilitates communication between components without them needing direct references to each other. It accomplishes this through:

1.  Request-response pattern (via `IRequest<TResponse>` and `IInvocationHandler<TRequest, TResponse>`)
2.  Command pattern with no return value (via `IRequest` and `IInvocationHandler<TRequest, Empty>`)
3.  Long/polling pattern (via `IStreamRequest<TResponse>` and `IStreamInvocationHandler<TRequest, Empty>`)
4.  Publish-subscribe pattern (via `IMessage` and `IMessageHandler<TMessage>`)

The library targets multiple .NET frameworks (netstandard2.0, net6.0, net8.0, net9.0) ensuring broad compatibility across .NET applications.

Key Components and Architecture
-------------------------------

RouteDispatcher is built around a few core interfaces that form its foundation. The following diagram illustrates these components and their relationships:

### Core Interfaces

|Interface|Purpose|
|-|-|
| IDispatcher | Main entry point for client code to send requests and broadcast messages |
| IRequest<TResponse> | Marker interface for requests that return a response |
| IRequest | Marker interface for requests that don't return a response |
| IMessage | Marker interface for messages to be broadcast to multiple handlers |
| IInvocationHandler<TRequest,TResponse> | Handler for processing requests and returning responses |
| IMessageHandler<TMessage> | Handler for processing broadcast messages|

Cross-Platform Support
----------------------

RouteDispatcher supports multiple .NET frameworks to ensure broad compatibility:

The library targets:

*   .NET Standard 2.0 for maximum compatibility
*   .NET 6.0 (LTS)
*   .NET 8.0 (LTS)
*   .NET 9.0 (Latest)

Each target framework has dedicated test projects to ensure functionality across versions.

Conclusion
----------

RouteDispatcher provides a lightweight yet powerful implementation of the mediator pattern for .NET applications. Its simple interface design and flexible configuration options make it suitable for a wide range of applications, from small projects to enterprise systems.