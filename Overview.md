# Major Concepts
Conceptually, PHPunk can be understood in four sections. Each section addresses a specific set of needs for a typical web application, as described below.

## Application Components
This section provides the main application architecture:
* Controllers & Templates
* URL Router/Parser/Builder
* User authorization

## Database API
This section provides the long-term data access that the main application architecture is built on:
* Table structures and relationships
* Queries and results

## Utilities
This section provides general-purpose classes and functions that are used by PHPunk but are not inherently related to the main application architecture:
* Mutable objects
* Secure tokens
* Data caching

## Legacy Support
This section doesn't offer any new functionality but provides implementations of required functions and constants that may be unavailable in older versions of PHP:
* Hashing and encryption
* HTTP request handling
* Type casting