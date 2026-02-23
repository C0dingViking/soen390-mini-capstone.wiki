# Overview

The system uses the [Model-View-ViewModel](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) architectural pattern (MVVM). MVVM is an architectural pattern that separates concerns into Views, View Models, and Models. In Flutter applications, this is commonly simplified into a UI layer and a data layer. However, the version of MVVM used for this project includes a third layer, the logic layer. Adding this optional layer promotes the [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) principle and it will help manage the size of the View models since they are no longer responsible for the bulk of the application's business logic. 

<p align="center">
<img width="80%" height="auto" alt="MVVM diagram with UI layer, Logic layer and Data layer" src="https://github.com/user-attachments/assets/6d5274ad-beb8-4523-a940-ff4041e9a64c" />
</p>

The MVVM architectural style was chosen since it is the architecture recommended by Flutter <sup>[1](https://docs.flutter.dev/app-architecture/guide)</sup>. Aligning the project with Flutter’s recommended architecture ensures strong compatibility with the framework’s design principles and best practices.  

Following a widely adopted architecture also provides access to a larger ecosystem of documentation, examples, and community support, which simplifies maintenance and reduces the risk of architectural inconsistencies as the application evolves.  

Additionally, Flutter’s widget-based UI paradigm integrates naturally with a layered architecture such as MVVM. The clear separation between Views, View Models, and the underlying data and logic layers promotes separation of concerns, improves testability, and allows UI components to remain lightweight and focused solely on presentation.


## UI Layer

The UI layer is responsible for interacting with the user. It is the layer that will display the application's data, such as the map, and it will receive user inputs, such as selecting a building. Based on the MVVM design pattern, the UI layer will have two architectural components:

### Views

Views describe how to present the data to the user. In other words, Views will define the widgets needed for features. Views are responsible for passing the user inputs to the View models. Views should not contain any business logic and they should be passed all the data they need to display by the View models.
According to the Flutter documentation<sup>[1](https://docs.flutter.dev/app-architecture/guide)</sup>, the only logic a View can have is:
- Simple if-statements to show and hide widgets based on a flag or nullable field in the view model
- Animation logic
- Layout logic based on device information, like screen size or orientation.
- Simple routing logic

### View Models

View models contain the logic to convert data into presentable data for the user. View models request the required data from [interactors](#interactors) based on the inputs they receive from Views. 
A view model's main responsibilities include:
- Requesting data from [interactors](#interactors) and formatting it such that it can be presented by the view
- Maintaining the current state needed in the view, so that the view can be rebuilt without loosing data, for example, a field that remembers what building the user selected.
- Exposes callbacks, called commands, to the view that can be attached to an event handler.

> Every View should have a View model, hence they should have a one to one relationship.  
> Commands are named for the [command pattern](https://en.wikipedia.org/wiki/Command_pattern), and are Dart functions that allow views to execute complex logic without knowledge of its implementation.

## Logic Layer

The Logic layer is responsible for abstracting the business logic. The Logic layer contains classes are often called interactors or use-cases.

### Interactors

Interactors are responsible for making interactions between the UI and Data layers simpler and more reusable. They take data from [repositories](#repositories) and make it suitable for the UI layer.  
According to Flutter<sup>[1](https://docs.flutter.dev/app-architecture/guide)</sup>:
```
Use-cases are primarily used to encapsulate business logic that would otherwise live in the view model 
and meets one or more of the following conditions:
    1. Requires merging data from multiple repositories
    2. Is exceedingly complex
    3. The logic will be reused by different view models

This layer is optional because not all applications or features within an application have these requirements.
```

However, to promote [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns), interactors were used even when none of the conditions were met. Further, forcing the use of interactors helped maintain a consistent architecture.

## Data Layer

The data layer of our application handles the business data. Two pieces of architecture make up the data layer: services and repositories. These pieces  have well-defined inputs and outputs which simplifies their reusability and testability.

> Using MVVM language, services and repositories make up the application's model layer.

### Repositories

Repositories are the source of truth for our model data. They're responsible for polling data from services, and transforming that raw data into domain models. Domain models represent the data that the application needs, formatted in a way that our interactors can consume.

Repositories handle the business logic associated with services, such as:
- Caching
- Error handling
- Retry logic
- Refreshing data
- Polling services for new data
- Refreshing data based on user actions

### Services

Services are in the lowest layer of our architecture. They wrap API endpoints and expose asynchronous response objects, such as `Future` and `Stream` objects. They're only used to isolate data-loading, and they hold no state.  
Services are most helpful when the necessary data lives outside of our application's Dart code.  
Services and repositories have a many-to-many relationship. A single Repository can use several services, and a service can be used by multiple repositories. 

# Domain Model
[Draw.io](https://drive.google.com/file/d/1YkPlAj5CXzXP-p-JNcXWF0avcu3FAOzM/view?usp=sharing)

# Component Diagram
[Draw.io](https://drive.google.com/file/d/1m2n09zh4JZHja190wbNkmUmy-1x_KND7/view?usp=sharing)

# ER Diagram
*Needed only if we persist data*


# Class Diagram
[Draw.io](https://drive.google.com/file/d/1YHQFaBO7Z7lLDOczHCaAJeZcxcA32RWk/view)

# Design Patterns

## Implemented Design Patterns

### Singleton (GoF)

The singleton pattern is used for our ```LocationService``` which serves as a listener for the device's location. This decision was made since ```Location``` should have a single source of truth. Having more instances of this service would not only lead to performance issues, but also lead to inconsistencies between the listeners of the device's location. This design pattern is crucial to the scalability of our application since it reduces code bloat and ensures that any class using ```LocationService``` as a dependency has consistent data.

### Adapter (GoF)

The adapter pattern is deployed throughout the project and allows us to convert between JSON and domain objects. This is important when using external APIs such as the ```Concordia Open Data API``` or ```Google APIs```. It allows us to decouple the core domain model from external data formats that we cannot control. It improves maintainability, reliability, and testability since the adapter is modular and can be tested independently. As our project scales and adds services, it's important that we don't increase coupling with external services and maintain control.

### Observer (GoF)

The observer pattern is used for Google authentication to fetch calendar data. Different widgets subscribe to the ```LoginViewModel``` in order to get notified of state changes from Firebase auth. It allows components to be reactive without coupling components to improve testability and maintainability. This design pattern is important for the progression of our project as the pattern will allow for features to use a single state and isolate external services.

### Publish-Subscribe Pattern (Concurrency)

The pub-sub pattern is implemented with the publisher ```LocationService``` and its subscribers in ```HomeViewModel```. It allows the publisher to publish to multiple subscribers without tight coupling and without polling. It enables subscribers to get the same updates without modifying the publisher for different needs. As new subscribers may be needed, it will allow us to maintain the same publisher as features expand. This pattern supports scalability and maintainability.

### Authorization Enforcer (Security)

The authentication enforcer pattern is designed to prevent users from accessing features that require authentication. An example is the google calendar feature which requires google authentication before proceeding. As development continues, we need to ensure that this pattern is considered for protected features.

### Least Privilege (Security)

The least privilege pattern ensures that a user, process, or component is granted only the minimum permissions required to perform its intended function. In this project, ```LocationService``` enforces permission gating by explicitly checking for location access rather than assuming it has been granted, thereby protecting user privacy and preventing unauthorized data access. Similarly, the Google Calendar integration requests only the specific calendar OAuth scope instead of full Google account access, limiting exposure if credentials are compromised. By restricting permissions to only what is necessary, the system reduces the potential impact of security breaches and helps safeguard user data.

## Design Pattern Investigation
[Design Pattern Investigation](https://github.com/C0dingViking/soen390-mini-capstone/wiki/Design-Pattern-Investigation)

# External Libraries

Below is an analysis of Flutter plugins that may be used in the project.

## Account

### [amplify_auth_cognito](https://pub.dev/packages/amplify_auth_cognito)

#### Pros

The plugin manages authentication via AWS Cognito. It supports email/password, phone authentication, and social logins like Google, Facebook, and Apple. It Can be integrated with other AWS. Works on both Android and iOS.

#### Cons

There is no prebuilt UI widget for sign-in screens. The plugin requires an AWS account setup and configuration of Cognito user pools. The usage is limited by the free plan.

### [firebase_ui_auth](https://pub.dev/packages/firebase_ui_auth)

#### Pros

The plugin provides a prebuilt widget for the sign in screen. Authentication can be done via email and password. Existing Google, Apple, Facebook, Twitter, GitHub account login is also possible. It supports scope selection for account data access if using an existing account. Cloud storage of users is done via `cloud_firestore`. It is available on both Android and iOS. An implementation without the widget is available at [firebase_auth](https://pub.dev/packages/firebase_auth).

#### Cons

The free plan does not include phone authentication and has some [limitations](https://firebase.google.com/pricing) on monthly users.

### [google_sign_in](https://pub.dev/packages/google_sign_in)

#### Pros

The plugin provides Google account authentication. It also supports scopes selection for google account login. 

#### Cons

Does not support other platforms than Google. There is no build-in database. Doesn't come with a widget.

## Account Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[amplify_auth_cognito](https://pub.dev/packages/amplify_auth_cognito)** | Email/password authentication<br>Phone authentication<br>Social logins (Google, Facebook, Apple)<br>AWS service integration<br>Android & iOS support | No prebuilt UI widget<br>Requires AWS account setup<br>Cognito user pool configuration needed<br>Free plan limitations |
| **[firebase_ui_auth](https://pub.dev/packages/firebase_ui_auth)** | Prebuilt sign-in widget<br>Email/password authentication<br>Multiple social logins (Google, Apple, Facebook, Twitter, GitHub)<br>Scope selection support<br>Cloud storage via cloud_firestore<br>Android & iOS support | No phone authentication in free plan<br>Free plan has user limitations |
| **[google_sign_in](https://pub.dev/packages/google_sign_in)** | Google account authentication<br>Scope selection support<br>Android & iOS support | Google platform only<br>No built-in database<br>No prebuilt widget |


## Database

Persistent storage of data.

### [cloud_firestore](https://pub.dev/packages/cloud_firestore)

#### Pros

Data stored on the cloud which allows for sync across devices. Data organized in documents that are stored in collections. This allows for efficient data query. Support for offline caching of changes and automatic upload to the cloud repository when connection is recovered.

#### Cons

The free quota has [limitations](https://cloud.google.com/firestore/pricing) on the daily database usage. No access to the MongoDB integration without an Enterprise edition.

### [sqflite](https://pub.dev/packages/sqflite)

#### Pros

SQLite provides efficient write, read and updates to the stored data. Asynchronous operations allow for non blocking data manipulations. Officially recommended by Flutter for persistent storage. Provides helpers that wrap around the SQL calls. Android and iOS are fully supported.

#### Cons

SQLite knowledge is required to configure the schema of the database. The data is stored in a .db file on the machine which doesn't allow for seamless transition between devices.

### [mongo_dart](https://pub.dev/packages/mongo_dart)

#### Pros

A dart integration of MongoDB, an efficient and scalable database. Database can be hosted to allow access from different devices.

#### Cons

Requires an external hosting for the database to be accessible from different devices. The plugin is not widely used and may lack advanced features or have bugs that will not be addressed. Oriented towards servers and lacks security features that create potential risks if used in a mobile app.

## Database Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[cloud_firestore](https://pub.dev/packages/cloud_firestore)** | Cloud storage with sync across devices<br>Document/collection data model<br>Efficient querying<br>Offline caching + auto sync | Free quota limitations<br>No MongoDB integration without Enterprise |
| **[sqflite](https://pub.dev/packages/sqflite)** | Fast local read/write/update<br>Async operations<br>Official Flutter recommendation<br>SQL helpers<br>Android & iOS support | Requires SQL knowledge<br>Local `.db` storage only<br>No cross-device sync |
| **[mongo_dart](https://pub.dev/packages/mongo_dart)** | MongoDB integration in Dart<br>Scalable database system<br>Can be cloud-hosted | Requires external hosting<br>Low adoption<br>Limited features/support<br>Security risks for mobile apps |


## Location

Plugins that expose information related to the location of the device.

### [flutter_map_location_marker](https://pub.dev/packages/flutter_map_location_marker)

The plugin provides a widget to display the user’s current location on a [flutter_map](https://pub.dev/packages/flutter_map).

#### Pros

It integrates with `flutter_map` and automatically displays and updates the user’s position on the map. It supports Android and iOS. It shows the device's heading out of the box with the help of [flutter_compass](https://pub.dev/packages/flutter_compass).

#### Cons

Its functionality is limited to map visualization and does not handle permissions. It will only work alongside the `flutter_map` package.

### [geolocator](https://pub.dev/packages/geolocator)

#### Pros

It supports both IOS and Android mobile platforms. It reports the location services status and permissions on the device. It can get the current location and continuously fetch it if asked.

#### Cons

Platform specific configuration is requried (`Android Manifest` on Android and `Info.plist` on iOS). 

### [location](https://pub.dev/packages/location)

#### Pros

It supports both Android and iOS. It can retrieve the current location and provide continuous location updates. Permission handling is built in, which simplifies usage for basic location features. Callbacks on location change.

#### Cons

It offers less fine-grained control over accuracy and settings compared to `geolocator`. Platform-specific configuration is still required. It is less popular than `geolocator`.

## Location Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[flutter_map_location_marker](https://pub.dev/packages/flutter_map_location_marker)** | Integrates with flutter_map<br>Auto-updates user position<br>Shows device heading<br>Android & iOS support | Map visualization only<br>No permission handling<br>Requires flutter_map |
| **[geolocator](https://pub.dev/packages/geolocator)** | Reports location service status<br>Permission management<br>Current & continuous location<br>Android & iOS support | Platform-specific config needed |
| **[location](https://pub.dev/packages/location)** | Built-in permission handling<br>Current & continuous location<br>Android & iOS support | Platform-specific config needed<br>Less popular |

## UI/UX

### [fluentui_system_icons](https://pub.dev/packages/fluentui_system_icons)

The plugin provides access to Microsoft Fluent UI system icons for use in Flutter applications.

#### Pros

It offers a large and modern icon set that follows Fluent Design guidelines. The icons are optimized for different sizes and screen densities and integrate easily into Flutter widgets. It supports Android and iOS.

#### Cons

Its functionality is limited to providing icons only and does not include UI components. The Fluent visual style may not align with Material Design without additional customization. It adds an extra dependency solely for icon usage.

### [convex_bottom_bar](https://pub.dev/packages/convex_bottom_bar)

The plugin provides a customizable bottom navigation bar with a convex animated design.

#### Pros

It offers built-in animations and smooth transitions between navigation items. It is easy to integrate and requires minimal configuration. It supports Android and iOS and works well for applications with a small number of primary navigation destinations.

#### Cons

Its design flexibility is limited due to the convex shape. The visual style may not be suitable for all applications or design systems. Custom behavior beyond the provided animations is harder to implement.

### [bottom_navy_bar](https://pub.dev/packages/bottom_navy_bar)

The plugin provides a bottom navigation bar with animated transitions and customizable appearance.

#### Pros

It provides smooth animations between tabs and supports both icons and text labels. It allows customization of colors and styles to better match application branding. It supports Android and iOS.

#### Cons

It requires manual state management for navigation. It offers fewer built-in features compared to more complex navigation solutions. Accessibility support is more limited than Flutter’s default navigation widgets.

### [flex_color_scheme](https://pub.dev/packages/flex_color_scheme)

The plugin provides utilities for defining and managing Material color schemes and themes in Flutter.

#### Pros

It offers extensive control over application theming and supports both light and dark modes. It helps maintain consistent colors across the application and integrates well with Material Design. It supports Android and iOS.

#### Cons

It requires more configuration than Flutter’s default theming system. It introduces additional complexity for simple applications. It assumes familiarity with Material theming concepts.

## UI / UX Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[fluentui_system_icons](https://pub.dev/packages/fluentui_system_icons)** | Large modern icon set<br>Fluent Design style<br>Optimized for multiple sizes<br>Android & iOS support | Icons only<br>May not match Material Design|
| **[convex_bottom_bar](https://pub.dev/packages/convex_bottom_bar)** | Built-in animations<br>Distinctive convex design<br>Easy to integrate<br>Android & iOS support | Limited design flexibility<br>Not suitable for all UI styles |
| **[bottom_navy_bar](https://pub.dev/packages/bottom_navy_bar)** | Smooth tab animations<br>Customizable colors & styles<br>Icons and labels support<br>Android & iOS support | Manual state management<br>Limited accessibility features |
| **[flex_color_scheme](https://pub.dev/packages/flex_color_scheme)** | Advanced theming control<br>Light & dark mode support<br>Consistent branding<br>Android & iOS support | More complex setup<br>Overkill for small apps |


## Map

### [apple_maps_flutter](https://pub.dev/packages/apple_maps_flutter)

#### Pros

Provides a widget that embeds Apple maps into the mobile app. 

#### Cons

Works exclusively on iOS. The project hasn't seen much activity since 2023 and has many bugs according to the [github](https://github.com/fluttercommunity/apple_maps_flutter/issues) page.

### [google_maps_flutter](https://pub.dev/packages/google_maps_flutter)

#### Pros

Provides a widget thet embeds Google maps into the mobile app. The plugin is well documented and widely used. Supports vetor map features. Allows for high customization of layers and markers. Available on Android and iOS.

#### Cons

Relies on a Google Maps API key. Some heatmap features are unavailable.

### [google_navigation_flutter](https://pub.dev/packages/google_navigation_flutter)

#### Pros 

Provides a navigation widget for a seemless integration with Google maps. Continue navigation when the app is sent to background (only Android). The plugin is developed by the Google team.

#### Cons

The project is in early stages of development (Beta). Some feature are only available on Android. Permissions request for location and background execution must be acquired by the developper. 

### [flutter_map](https://pub.dev/packages/flutter_map)

### Pros

The project is open source. Supports various raster tile sources. Allows for thorough customization of layers and markers. Works on Android and iOS. Official map plugin recommended by Flutter.

### Cons

The plugin doesn't provide built in solutions for routing. Vector tile support is not available natively. 

## Map Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[apple_maps_flutter](https://pub.dev/packages/apple_maps_flutter)** | Embeds Apple Maps in Flutter app | iOS only<br>Inactive since 2023<br>Many reported bugs |
| **[google_maps_flutter](https://pub.dev/packages/google_maps_flutter)** | Well documented & widely used<br>Vector map support<br>High customization (layers & markers)<br>Android & iOS support | Requires Google Maps API key<br>Some heatmap features unavailable |
| **[google_navigation_flutter](https://pub.dev/packages/google_navigation_flutter)** | Navigation widget integration<br>Background navigation (Android)<br>Developed by Google | Beta stage<br>Some features Android-only<br>Manual permission handling required |
| **[flutter_map](https://pub.dev/packages/flutter_map)** | Open source<br>Multiple raster tile sources<br>High customization<br>Android & iOS support<br>Official Flutter recommendation | No built-in routing<br>No native vector tile support |

## Testing

### [test](https://pub.dev/packages/test)

The plugin provides a core testing framework for writing and running unit tests in Dart applications.

#### Pros

It supports unit and basic integration testing with a simple and expressive API. It integrates well with Dart tooling and supports test grouping, setup, and assertions. It works across platforms and is widely adopted in the Dart ecosystem.

#### Cons

It does not provide Flutter-specific widgets or utilities. It is not suitable for testing UI components on its own. Additional packages are required for widget or integration testing.

### [flutter_test](https://api.flutter.dev/flutter/flutter_test/)

The plugin provides testing utilities specifically designed for Flutter widget and UI testing.

#### Pros

It offers tools for widget testing, including rendering widgets in a test environment and simulating user interactions. It integrates tightly with the Flutter framework and supports golden tests and asynchronous UI testing. It supports Android, iOS, and web targets.

#### Cons

It is limited to Flutter applications and cannot be used for pure Dart projects. It is primarily focused on widget-level testing and does not cover full end-to-end scenarios. Tests can be slower compared to pure unit tests.

### [integration_test](https://github.com/flutter/flutter/tree/main/packages/integration_test)

> The package is shipped with Flutter, hence this is strictly speaking not an *External Library*, but it provides important functionality that is worth mentioning.

The plugin provides support for writing end-to-end integration tests for Flutter applications.

#### Pros

It allows testing complete user flows across multiple screens. It runs on real devices and emulators and integrates with Flutter’s testing framework. It supports Android, iOS, and web platforms.

#### Cons

It requires additional setup compared to unit and widget tests. Tests are slower to execute and more complex to maintain. Debugging failures can be more difficult than in unit tests.

## Test Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[test](https://pub.dev/packages/test)** | Core Dart testing framework<br>Simple API<br>Wide ecosystem adoption<br>Cross-platform | No Flutter UI testing<br>Not suitable for widgets |
| **[flutter_test](https://api.flutter.dev/flutter/flutter_test/)** | Widget testing tools<br>UI interaction simulation<br>Flutter integration<br>Multi-platform support | Flutter-only<br>Limited to widget tests<br>Slower than unit tests |
| **[integration_test](https://github.com/flutter/flutter/tree/main/packages/integration_test)** | End-to-end testing<br>Real device support<br>Multi-platform | More setup required<br>Slower execution<br>Harder to debug |


## Development

### [lints](https://pub.dev/packages/lints)

### [dart_style](https://pub.dev/packages/dart_style)

### [flutter_dotenv](https://pub.dev/packages/flutter_dotenv)

# References
- Flutter Architecture
  - [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide)
- Domain Model
  - [Domain Modeling by Example | codeburst](https://codeburst.io/rule-your-domain-model-d4beae6806c)
  - [Domain Modeling: What you need to know before coding | Thoughtworks Canada](https://www.thoughtworks.com/en-ca/insights/blog/agile-project-management/domain-modeling-what-you-need-to-know-before-coding)
- Component Diagram
  - [Component Based Diagram - Unified Modeling Language (UML) - GeeksforGeeks](https://www.geeksforgeeks.org/software-engineering/component-based-diagram/)
