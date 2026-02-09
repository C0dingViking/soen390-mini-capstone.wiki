# Unit Testing

## Tools

We are using the following tools for unit testing in our Flutter project:

- [**flutter_test**](https://api.flutter.dev/flutter/flutter_test/): Provides the main testing framework, including `test()`, `group()`, and `expect()` for assertions. We use it for testing models, interactors, repositories, and widget behavior.
- [**mocktail**](https://pub.dev/packages/mocktail): Used to create mocks and stubs for dependencies, allowing us to isolate units during testing without relying on real implementations.

## Units to Test

Our unit testing strategy focuses on the following components:

1. **Views**: UI components are tested using *widget tests* to ensure they render correctly and respond appropriately to user input and state changes.
2. **Model-Views**: Both *unit tests* and *widget tests* are used to verify that view models process data correctly and update the UI as intended.
3. **Models**: *Unit tests* validate the behavior and integrity of data models, including equality, serialization, and deserialization.
4. **Interactors**: Business logic is tested with *unit tests* to ensure proper execution, handling of edge cases, and correct interaction with other components.
5. **Repositories**: *Unit tests* verify that repositories correctly manage data access and storage, with mocks or stubs used to simulate external dependencies.

This approach ensures that all core functionality is systematically verified, providing a robust foundation for project reliability and maintainability.

## Units Not Tested

We intentionally **do not unit test**:

- **Auto-generated files**: These are created by code generation tools and are assumed to be correct.
- **Simple methods**: Trivial methods like `toString()` are not tested, allowing us to focus on components where testing provides meaningful validation.
- **Theme files**: UI theme definitions are not unit tested, as they do not contain logic that requires verification.

## Components Not Suitable for Unit Testing

Some components cannot be tested purely with unit tests:

- **UI rendering in isolation**: Full rendering and interaction are tested with **widget tests**, since *unit tests* cannot simulate Flutter's widget tree or build context.
- **External services**: Once integrated, repositories or interactors that depend on live APIs cannot be fully unit-tested without mocks. In these cases, we will use **mocktail** to simulate responses.

This strategy ensures that the core logic and data handling in the project are thoroughly tested, while avoiding redundant testing of trivial or auto-generated code.

# Test Code Coverage

## Sprint 2 Code Coverage

<p align="center">
<img width="85%" height="auto" alt="2026-02-09-112626_hyprshot" src="https://github.com/user-attachments/assets/e6ae38cd-0f70-4db3-95bb-398188f9a2c0" />
</p>

# Acceptance Testing

|Sprint|Link to Acceptance Test Issues|
|:------:|:----------:|
|Sprint 2| [Sprint 2 ATs](https://github.com/C0dingViking/soen390-mini-capstone/issues?q=is%3Aissue%20milestone%3A%22Sprint%202%22%20label%3A%22acceptance%20test%22)|


# System/E2E Tests

## [US 1.1](https://github.com/C0dingViking/soen390-mini-capstone/issues/8)

https://github.com/user-attachments/assets/257d160a-9a76-4180-baac-40cbb31e39c2

# Usability Testing


## Metrics


## Tools


## User Group Characteristics/Load Characteristics


## Test Results


## Analysis and Actions