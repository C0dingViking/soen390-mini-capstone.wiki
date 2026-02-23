The goal of this page is to identify potential improvements in our code base by implementing common design patterns. This would enhance characteristics like scalability, maintainability, and reusability.

# Strategy Pattern

Currently, the transportation mode is coupled to ```directions_service.dart```. This leads to the classes with ```DirectionsService``` as a dependency to have a lot of conditionals based on the transportation type. By introducing the strategy pattern through an interface like ```RouteStrategy``` with concrete implementations for each transportation type, the number of conditionals should drop dramatically. Additionally, common logic can be shared through the interface. Implementing this design pattern would improve scalability if ever a new transport type needs to be added, and would increase testability as the code would be more modular. 

# Adapter Pattern

The project has a directory called ```converters``` that serve as adapters for json formats. There currently exists classes in the ```models``` directory that could benefit from the adapter pattern. One example is the ```academic_class.dart``` model which implements behaviour to convert from an ```Event``` to a ```AcademicClass``` domain object. This logic should be moved to an adapter class to isolate domain models from conversion logic, improve testabiity, and ensure single responsbility. A similar case can be made for ```room.dart``` and ```building.dart```.

# State pattern

The ```HomeViewModel``` is starting to become bloated with booleans intended to manage state like ```isLoading```, ```isLoadingRoutes```, ```isResolvingPlace```. Using the State pattern we can unify the management of these state variables with classes that define relevant fields or that serve as enums for the single state variable in ```HomeViewModel```. This would improve testability, maintainability, and scalability as we no longer have to manage booleans and instead check a single state. It would also make debugging simpler.