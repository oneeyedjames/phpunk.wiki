# Resource-Oriented Architecture
PHPunk is built around the idea that applications are fundamentally collections of data (referred to here as _resources_) with pre-defined representations and transformations (collectively referred to here as _behaviors_).

## Resources
Resources are the construct that PHPunk uses to group data types with their type-specific behaviors. They are the backbone of a PHPunk application. PHPunk makes a few assumptions about the internal schema of your application's resources:
* Each resource contains a field called `id` that uniquely identifies each object
* Resources will generally have relationships to each other. (More on this in the database section.)

A phonebook app, for instance, might have resources like this:
* Contact
* PhoneNumber
* PhoneNumberType

## Behaviors
Behaviors in PHPunk fall into two categories: _actions_ are the transformations that your application's data undergoes while _views_ are the ways your application presents its data to its users. Most behaviors will be specific to a resource, although an application will generally have a few supplemental behaviors that are not. A dashboard view or login action are common examples of non-resource-specific behaviors.

### Actions
Actions perform server-side tasks like saving and deleting records. By default, all resources will recognize actions for _save_ and _delete_.

### Views
Views render content in various form factors for the web. By default, all resources will recognize views for _index_, _item_, _list_, _grid_, and _form_.

# Major Concepts
Conceptually, PHPunk can be understood in four sections. Each section addresses a specific set of needs for a typical web application, as described below.

## Application Components
This section provides the main application architecture:
* Models, Controllers & Templates
* URL Router/Parser/Builder
* User authorization

## [Database API](https://github.com/oneeyedjames/phpunk/wiki/Database-API)
This section provides the long-term data access that the main application architecture is built on:
* [Table structures and relationships](https://github.com/oneeyedjames/phpunk/wiki/Database-API#table-structures-and-relationships)
* [Queries and results](https://github.com/oneeyedjames/phpunk/wiki/Database-API#queries-and-results)

## Utilities
This section provides general-purpose classes and functions that are used by PHPunk but are not inherently related to the main application architecture:
* [Mutable objects](https://github.com/oneeyedjames/phpunk/wiki/Mutable-Objects)
* Secure tokens
* Data caching

## Legacy Support
This section doesn't offer any new functionality but provides implementations of required functions and constants that may be unavailable in older versions of PHP:
* Hashing and encryption
* HTTP request handling
* Type casting