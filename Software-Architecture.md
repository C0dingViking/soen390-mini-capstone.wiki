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

## Map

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

It supports both IOS and Android mobile platforms. It reports the location services status and permissions on the device. It can get the current location and continously fetch it if asked.

#### Cons

Platform specific configuration is requried (`Android Manifest` on Android and `Info.plist` on IOS). The plugin has not seen an update in the last 6 months.

### [location](https://pub.dev/packages/location)

#### Pros

It supports both Android and iOS. It can retrieve the current location and provide continuous location updates. Permission handling is built in, which simplifies usage for basic location features.

#### Cons

It offers less fine-grained control over accuracy and settings compared to `geolocator`. Advanced features such as geofencing or robust background tracking are limited. Platform-specific configuration is still required.

## Location Plugins Summary

| Plugin | Pros | Cons |
|--------|------|------|
| **[flutter_map_location_marker](https://pub.dev/packages/flutter_map_location_marker)** | Integrates with flutter_map<br>Auto-updates user position<br>Shows device heading<br>Android & iOS support | Map visualization only<br>No permission handling<br>Requires flutter_map |
| **[geolocator](https://pub.dev/packages/geolocator)** | Reports location service status<br>Permission management<br>Current & continuous location<br>Android & iOS support | Platform-specific config needed<br>No updates in 6 months |
| **[location](https://pub.dev/packages/location)** | Built-in permission handling<br>Current & continuous location<br>Android & iOS support | Less fine-grained control<br>Limited advanced features<br>Platform-specific config needed |

## Database

## Test

# References
- Flutter Architecture
  - [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide)
- Domain Model
  - [Domain Modeling by Example | codeburst](https://codeburst.io/rule-your-domain-model-d4beae6806c)
  - [Domain Modeling: What you need to know before coding | Thoughtworks Canada](https://www.thoughtworks.com/en-ca/insights/blog/agile-project-management/domain-modeling-what-you-need-to-know-before-coding)
- Component Diagram
  - [Component Based Diagram - Unified Modeling Language (UML) - GeeksforGeeks](https://www.geeksforgeeks.org/software-engineering/component-based-diagram/)


