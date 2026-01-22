# Overview


# Domain Model
[Draw.io](https://drive.google.com/file/d/1YkPlAj5CXzXP-p-JNcXWF0avcu3FAOzM/view?usp=sharing)

# Component Diagram
[Draw.io](https://drive.google.com/file/d/1m2n09zh4JZHja190wbNkmUmy-1x_KND7/view?usp=sharing)

# ER Diagram
*Needed only if we persist data*


# Class Diagram


# Design Patterns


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

### [drift](https://pub.dev/packages/drift)

#### Pros

#### Cons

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

### [convex_bottom_bar](https://pub.dev/packages/convex_bottom_bar)

### [bottom_navy_bar](https://pub.dev/packages/bottom_navy_bar)

### [flex_color_scheme](https://pub.dev/packages/flex_color_scheme)

## Map

### [apple_maps_flutter](https://pub.dev/packages/apple_maps_flutter)

### [flutter_map](https://pub.dev/packages/flutter_map)

### [google_maps_flutter](https://pub.dev/packages/google_maps_flutter)

## Test

### [flutter_test](https://api.flutter.dev/flutter/flutter_test/)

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


