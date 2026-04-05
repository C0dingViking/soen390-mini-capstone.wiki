# Unit Testing

## Test Reports

### Sprint 2

The report for Sprint 2 can be found as an html page under [docs/sprint2_test_report](https://github.com/C0dingViking/soen390-mini-capstone/blob/Sprint-3/docs/sprint2_test_report/test-report.html). The file needs to be downloaded and opened in a browser to be viewed.
> This report was generated after the end of Sprint 2 (February 22nd). However, it was generated only using code from Sprint 1 and 2. This report is also in a different format due to it being generated locally instead of on our CI.

### Sprint 3

The report for Sprint 3 can currently be found as an artifact at this [link](https://github.com/C0dingViking/soen390-mini-capstone/runs/64477512517#r0).  
A snippet can be found below.

<p align="center">
  <img width="85%" height="auto" alt="Sprint 3 test report" src="https://github.com/user-attachments/assets/da8a60c2-6e05-4edd-b8f4-f62326f6f070" />
</p>

### Sprint 4

The report for Sprint 4 can currently be found as an artifact at this [link](https://github.com/C0dingViking/soen390-mini-capstone/runs/66214246048#r0).  
A snippet can be found below.

<p align="center">
  <img width="85%" height="auto" alt="Sprint 4 test report" src="https://github.com/user-attachments/assets/a1626ef1-4561-4c55-8528-5715f968674a" />
</p>

### Sprint 5

The report for Sprint 5 can currently be found as an artifact at this [link](https://github.com/C0dingViking/soen390-mini-capstone/runs/68201670004#r0).  
A snippet can be found below.

<p align="center">
  <img width="85%" height="auto" alt="Sprint 5 test report" src="https://github.com/user-attachments/assets/d910758d-3412-4bc1-87e8-617ad131ece8" />
</p>

### Sprint 6

The report for Sprint 6 can currently be found as an artifact at this [link](https://github.com/C0dingViking/soen390-mini-capstone/runs/70017463938#r0).  
A snippet can be found below.

<p align="center">
  <img width="85%" height="auto" alt="Sprint 6 test report" src="./assets/sprint6_test_report.png" />
</p>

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
  <img width="85%" height="auto" alt="Sprint 2 Code Coverage" src="https://github.com/user-attachments/assets/e6ae38cd-0f70-4db3-95bb-398188f9a2c0" />
</p>

## Sprint 3 Code Coverage

<p align="center">
  <img width="85%" height="auto" alt="Sprint 3 Code Coverage" src="https://github.com/user-attachments/assets/f3096c16-5092-487c-b82e-8535564339a0" />
</p>

## Sprint 4 Code Coverage

<p align="center">
  <img width="85%" height="auto" alt="Sprint 4 Code Coverage" src="https://github.com/user-attachments/assets/52d59622-4907-41d1-bd6a-f4f844246a72" />
</p>

## Sprint 5 Code Coverage

<p align="center">
  <img width="85%" height="auto" alt="Sprint 5 Code Coverage" src="https://github.com/user-attachments/assets/8587f642-6e9d-4eae-9676-778fb13a322b" />
</p>

## Sprint 6 Code Coverage

<p align="center">
  <img width="85%" height="auto" alt="Sprint 6 Code Coverage" src="./assets/sprint6_code_coverage.png" />
</p>

# Acceptance Testing

|Sprint|Link to Acceptance Test Issues|
|:------:|:----------:|
|Sprint 2| [Sprint 2 ATs](https://github.com/C0dingViking/soen390-mini-capstone/issues?q=is%3Aissue%20milestone%3A%22Sprint%202%22%20label%3A%22acceptance%20test%22)|
|Sprint 3| [Sprint 3 ATs](https://github.com/C0dingViking/soen390-mini-capstone/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22acceptance%20test%22%20milestone%3A%22Sprint%203%22%20sort%3Acreated-asc)|
|Sprint 4|[Sprint 4 ATs](https://github.com/C0dingViking/soen390-mini-capstone/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22acceptance%20test%22%20milestone%3A%22Sprint%204%22%20sort%3Acreated-asc)|
|Sprint 5| [Sprint 5 ATs](https://github.com/C0dingViking/soen390-mini-capstone/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22acceptance%20test%22%20milestone%3A%22Sprint%205%22%20sort%3Acreated-asc)|
|Sprint 6| [Sprint 6 ATs](https://github.com/C0dingViking/soen390-mini-capstone/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22acceptance%20test%22%20milestone%3A%22Sprint%206%22%20sort%3Acreated-asc)|

# System/E2E Tests

The project uses the Patrol framework for end‑to‑end testing. It was chosen because Patrol can interact with both Flutter widgets and native UI elements, such as permission dialogs, system pop‑ups, and platform‑specific screens. It lets us test the app the same way a real user interacts with it. All Patrol tests are stored in the folder concordia_campus_guide/patrol_test. A single Patrol e2e test typically takes around four minutes to run, and executing the full suite would significantly slow down CI feedback cycles. Instead, e2e tests are run manually or in dedicated workflows where their longer execution time is acceptable. GIFs for the corresponding user stories are presented below:

All the GIFs of the E2E tests can be found in the [`concordia_campus_guide/patrol_test/GIFs`](https://github.com/C0dingViking/soen390-mini-capstone/tree/main/concordia_campus_guide/patrol_test/GIFs) folder.

## [US 1.1](https://github.com/C0dingViking/soen390-mini-capstone/issues/8) [US 1.2](https://github.com/C0dingViking/soen390-mini-capstone/issues/9) [US 1.3](https://github.com/C0dingViking/soen390-mini-capstone/issues/10)

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_11_12_13.gif)

## [US 1.4](https://github.com/C0dingViking/soen390-mini-capstone/issues/11)

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_14.gif)

## [US 1.5](https://github.com/C0dingViking/soen390-mini-capstone/issues/12)

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_15.gif)

## [US 2.1](https://github.com/C0dingViking/soen390-mini-capstone/issues/14) [US 2.4](https://github.com/C0dingViking/soen390-mini-capstone/issues/17) 

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_21_24.gif)

## [US 2.2](https://github.com/C0dingViking/soen390-mini-capstone/issues/15) [US 2.3](https://github.com/C0dingViking/soen390-mini-capstone/issues/16)

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_22_23.gif)

## [US 2.5](https://github.com/C0dingViking/soen390-mini-capstone/issues/18) [US 2.7](https://github.com/C0dingViking/soen390-mini-capstone/issues/107) 

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_25_27.gif)

## [US 2.6](https://github.com/C0dingViking/soen390-mini-capstone/issues/19)

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_26.gif)

## [US 2.8](https://github.com/C0dingViking/soen390-mini-capstone/issues/108)

[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_28.gif)

## [US 3.1](https://github.com/C0dingViking/soen390-mini-capstone/issues/26)
[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/Sprint-5/concordia_campus_guide/patrol_test/GIFs/US3.1%20E2E%20Recording.gif)

## [US 3.2](https://github.com/C0dingViking/soen390-mini-capstone/issues/27)
[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/Sprint-5/concordia_campus_guide/patrol_test/GIFs/US3.2%20E2E%20Recording.gif)

## [US 3.3](https://github.com/C0dingViking/soen390-mini-capstone/issues/28)
Precondition:
User must have signed into google account once before in the app as to accept permissions to access their google calendar details.  
[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/Sprint-5/concordia_campus_guide/patrol_test/GIFs/US3.3%20E2E%20Recording.gif)

## [US 3.4](https://github.com/C0dingViking/soen390-mini-capstone/issues/29)
[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/Sprint-5/concordia_campus_guide/patrol_test/GIFs/US3.4%20E2E%20Recording.gif)

## [US 4.1](https://github.com/C0dingViking/soen390-mini-capstone/issues/32) & [US 4.2](https://github.com/C0dingViking/soen390-mini-capstone/issues/33)
[gif](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_US-4.1_4.2.gif)

## [US 4.3](https://github.com/C0dingViking/soen390-mini-capstone/issues/34)
[gif](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_US-4.3.gif)

## [US 4.6](https://github.com/C0dingViking/soen390-mini-capstone/issues/41)
No E2E test can be created for this user story due to limitations with Patrol. The icons for the indoor point of interests are integrated into the SVGs for the maps, hence Patrol cannot detect them and ensure that they are present.

## [US 4.7](https://github.com/C0dingViking/soen390-mini-capstone/issues/42)
[gif](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_US-4.7.gif)

## [US 5.1](https://github.com/C0dingViking/soen390-mini-capstone/issues/39)
[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_51.gif)

## [US 5.2](https://github.com/C0dingViking/soen390-mini-capstone/issues/40)
[[gif]](https://github.com/C0dingViking/soen390-mini-capstone/blob/main/concordia_campus_guide/patrol_test/GIFs/E2E_52.gif)

# Usability Testing

## Metrics

The metrics that will be gathered for analysis during the usability test can be split into three different categories:

### Task-Based Metrics

* **Success Rate**: the percentage of test goals a user can complete successfully without assistance. For an unmoderated test, success is defined as completing a test without an error (see next point).
* **Error Rate**: the percentage of errors made during a test versus the required actions. An error in this context is defined as an unneeded step performed by the user that doesn't help them complete the test goal (e.g. Misinterpreting an icon and clicking the wrong button).
* **Time Spent**: the time spent completing each task goal.

### Observations

The following metrics are _inferential notes_ to be taken by the observer. While they may not represent the user's opinion of the app, they are helpful to identify points in the app's functionality or behaviour that should be updated in future iterations.
* **Points of Hesitation**: test steps that make the user hesitate or express uncertainty on how to proceed (Used to identify confusing design choices).
* **Points of Frustration**: test steps that frustrate the user (Used to identify frustrating design choices).

### User-Based Metrics

* **User Satisfaction Rating**: a Likert scale rating for whether the user felt the app was satisfying to use to accomplish the test objectives (responses ranging from "I strongly agree to I strongly disagree").
* **User Difficulty Score**: a Likert scale rating for whether the user felt the app was intuitive to use to accomplish the test objectives (responses ranging from "Very intuitive to Very unintuitive").

In addition to these metrics, a general open-ended question should be asked to the test users allowing them to share any thoughts, comments, or criticisms about their experience. 

## Tools

### Integrated SDK Tools

We researched several tools that make use of software integration to gather detailed analytics about user behaviour when viewing the app. One of the biggest contenders was **UXCam**, a service specially designed for UX analysis. They offer incredibly useful tools such as screen recordings, a timeline of user gestures, screen analytics, heatmaps, and more. The report is then generated and accessed through their dashboard which allows for detailed analysis of each test session. All of these services are easily used in the app using a small code snippet from their Flutter plugin. Unfortunately, UXCam does not offer a suitable free tier or a student plan for their services, making it unusable in our context.

The second option was to use **OpenReplay**, a similar tool to UXCam offering many of the same features. Their free plan allows access to both a self-hosted and cloud version of the service which has access to all of the tools they provide in a more limited capacity. Unfortunately, OpenReplay does not support Flutter natively and would not be suitable for mobile development.

Other services with SDKs that were researched had potential, but largely were not usable due to lack of free resources for students.

### Screen Recorder Tools

We also researched several tools that provide screen recording of the user’s session and sometimes additional overlays to track gestures. These methods often require the user to set up the app’s test build APK on their device or make use of an emulator. The most popular option was **Maze**, which provides similar information as UXCam and OpenReplay but via their own app instead. For mobile testing, the test user would need to download Maze’s app and then join a study. It would then provide them tasks and record their interactions with the test build and provide a report to be analyzed. Unfortunately, their free plan does not provide access to the mobile app which decreases the efficiency of the test. The popular alternative is **Lookback**, a competitor that largely offers similar services as Maze with a mobile app. Lookback’s free trial is suitable for the project, offering 5 test sessions for free and data retention for up to 60 days, long enough to last the duration of the project’s usability tests.

### Selected Option (Lookback)

As mentioned, Lookback uses it's own app, Lookback Participate, to monitor a user session with the test build. For any mobile test, the test user would need to set-up the app's test APK on their own device and then join a session via the Participate app to get started. Lookback will then record the active session, including microphone and camera if permitted, and walk the user through a number of self-monitored tests. Lookback does not generate a report, meaning the video recordings of each session will need to reviewed by the test's organizer to gather the aforementioned metrics. Furthermore, unlike some paid tools, Lookback does not record metrics or track gestures for *unmoderated* tests. They must instead be inferred by the recordings collected in the test. If the test organizer needs gestures or taps recorded for their analysis, they must adapt their test to be moderated and be present for each session.

The main motive behind using Lookback over a simpler solution like simple Zoom meetings is that it allows the test to be standardized for all users and conducted asynchronously. Allowing the users to complete the test whenever they please without the pressure of a moderator observing them allows them to take the test more honestly and encourage them to give critical feedback they may hesitate to give with company.

Lookback's set-up process is easy and is done as follows:
1. Create a new Lookback account using the [free trial](https://auth.lookback.io/register?hsLang=en).
2. Create a new Organization for the team.
3. In the dashboard, create a new project. 
4. Click "Create new round" on the following screen. For the test type, select "Tasks" under the "Unmoderated" category. For the participants, choose the second option to invite users based on a URL.
5. In the Tasks Setup Settings, configure the settings for the usability test. Ensure that the device requirements permits only Android devices.
6. In the Tasks Test Setup, create the actual usability test. This includes each individual task that the user needs to complete (the user will be responsible for going back and forth between the test APK and Lookback Participate to progress through the test suite).
7. Send the particpant link to each of the test users (up to 5 with the free plan).

For the User-Based metrics, additional tasks should be created at the end of the test suite to ask the user to explain their answer to each question. Since Lookback provides no options for users typing feedback, it's easiest to ask them directly and have them explain themselves using their microphone or by screen sharing themselves typing into a notes app. It's recommended to ask the user to 1) silence notifications and 2) close any unrelated apps while the test is being done, as the screen recorder will record anything the user does. Lookback doesn't know which app is being tested, so the entire session is recorded.

After a test user completes their test, a recording of their session can be found under Rounds > Tasks on the main dashboard for the project. These test sessions can be annotated with notes by the test organizer and used to create a report analyzing the metrics mentioned in the previous session. Note that with the free plan of Lookback, sessions cannot be exported and have an expiration date of 60 days. If needed beyond 60 days, the test organizer should record or save the sessions and any report they created for future use. Once the project is complete, the test data should be destroyed to guarantee the data security to the test users. This can be done through Lookback by deleting the project.

### Test Step Design Template

To aid in creating each test step, the following template can be used. This can help clarify under which conditions a user can fail a test case.

|Test Step|Test Title|Test Description|Expected Nb. Steps|Max Time Expected|Expected Difficulty|Notes|
|:--------|:--------:|:--------------:|:-----------------|:----------------|:------------------|:----|
| 1 | Navigate to Hall| Click the search bar and select Hall as the destination. | 3 | 15s | Easy | | 

## User Group Characteristics/Load Characteristics

The usability test will prioritize the student experience as they are the main user base the application targets. If older testers or non-students make themselves available to take the usability test, they will be happily accepted and follow the same procedure as the others. 

The overall group’s characteristics are as follows:
* **Age**: 19 - 25.
* **Gender**: Mixed.
* **Language**: English.
* **Profession**: Undergraduate students of any major.
* **Technical Expertise**: baseline familiarity with using mobile devices and mapping software such as Google Maps, Apple Maps, or Waze.
* **Platform**: Android.
* **Campus Familiarity**: Mixed, ideally varying levels of familiarity.
* **Accessibility Level**: No physical or visual impairments (aside from colourblindness).

## Tests

|Test Number|Test Title|Test Description|Expected Nb. Steps|Max Time Expected|Expected Difficulty|Notes|
|:--|:-:|:-:|:--|:--|:--|:--|
|1|Login|Open the app and log in using a valid Google account.|5|45s|Easy|User must have a Google account.|
|2|Toggle Between Campuses|Navigate to the Downtown SGW campus, then toggle to the Loyola campus. Lastly, toggle back to your own location|3|45s|Easy|Ask if user thins buttons are clear|
|3|Walking Route to JMSB|From current location, find a route to the JMSB building using **walking** mode.|3|45s|Easy|Ensure user can find the route's estimated time.|
|4|Hall Building Opening Hours|Navigate to the Hall building’s info page and find tomorrow’s opening hours.|3|60s|Hard||
|5|Biking Route to Webster Library|From current location, find a route to the Webster Library using **biking** mode.|3|60s|Medium|Ensure user can find the route's estimated time.|
|6|Shuttle Route from Hall to Vanier Library|Plan a route from the Hall building (SGW) to Vanier Library (Loyola) using **Concordia shuttle** mode.|4|75s|Medium|Ensure user can find the route's estimated time.|
|7|Future Public Transit Route to Vanier Extension|Plan a route to the Vanier Extension building from current location using **public transit** arriving at 10:00 AM.|4|90s|Hard|Ensure proposed departure time, estimated travel time, and route details are shown.|
|8|Access Indoor Maps|Navigate to the indoor maps for the Hall building and go to the 8th floor|5|90s|Hard|Ensure the user can read room numbers.|
|9|Select Indoor Destination|Navigate to the indoor maps for the Hall building, go to the 9th floor and select room H964 as a destination|6|110s|Hard|Ensure user acknowledges the change in destination.|


> [!NOTE]
> No tasks include calendar integration due to the complexity of ensuring only Concordia users would have access to them and by the fact that a specific Google Chrome extension is needed for the functionality to work.

## Test Results

### Pilot Session
The full report for the pilot session can be read on the [Pilot Usability Test Report](https://github.com/C0dingViking/soen390-mini-capstone/wiki/Pilot-Usability-Testing-Report) page of this wiki.

#### Key Takeaways
1. Instructions need a bit of polishing.
	- They should include if setting a departure/arrival time is needed or not.
	- They should include both the full building name and the building code such that non-Concordia users can understand the instructions.
2. Having multiple links makes the set up process confusing.
	- Sadly this is unavoidable, but the impacts of having multiple links can be minimized by putting all the links the user will need in one area.
3. Users can select desired arrival/departure times, but they cannot select the day they desire. This decreases usability since users might want to plan future trips.
4. The building information pages are difficult to find.
	- This could be resolved by adding an extra access point to them via the hamburger menu.
5. The clickable markers get in the way when trying to access the buildings information page.
6. The android nav bar can get in the way of the UI. This could be resolved by:
	- Adding padding to the bottom of the screen to account for the nav bar
	- Making the nav bar visible only when swiping up from the bottom of the screen

### Full-Scale Report
The full report for the pilot session can be read on the [Full Scale Usability Testing Report](https://github.com/C0dingViking/soen390-mini-capstone/wiki/Full-Scale-Usability-Testing-Report) page of this wiki.

#### Key Takeaways
1. Indoor map access is unclear.  
	- Users experienced slight difficulty understanding the indoor map button.  
	- The icon is not widely recognized, especially by younger users, while older users recognize it.  
	- Consider changing the icon, adding an option in the hamburger menu, or using a text label instead of an icon.  
2. Android navigation bar obstructs important UI elements.  
	- It hides the waiting time for the Concordia shuttle and covers the current location and campus toggle buttons.  
	- Although still usable, this reduces visibility and may lead to misinterpretation of information.  
	- Layout adjustments or padding should be added to prevent overlap.
3. The visibility of the route details is limited.
	- The route details drawer would open partially and not show the route details.
	- Users who were less familiar with navigation applications did not instinctually know that more details were available in the drawer.
	- This could be remedied by increasing the default size of the drawer. 
4. Campus toggle affordance is insufficient.  
	- The toggle button is not clearly perceived as switchable.  
	- Non-Concordia users struggled to distinguish SGW from LOY and relied on the bottom-left indicator.  
	- Making the toggle more like a switch or adding explicit labels could increase perceived affordance.
5. Search results for certain buildings are incomplete.  
	- Searching for *JSMB* does not always display the custom building card.  
	- This reduces discoverability of supported buildings and hinders task completion.  
	- Improving search relevance and ensuring custom cards appear would help.
6. Map markers suggest functionality that is not available.  
	- Users expect clicking markers to open the building information page, but it currently does not.  
	- This mismatch reduces perceived interactivity.  
	- Linking markers to the information page would align with user expectations.

## Actions
Made [EPIC-6](https://github.com/C0dingViking/soen390-mini-capstone/issues/125) to address the usability issues detected during the usability tests.
The user stories of the EPIC were completed during Sprint 6.

### Pull Requests that Addressed Usability Issues
- [US-6.1 (PR #163)](https://github.com/C0dingViking/soen390-mini-capstone/pull/163)
- [US-6.2 (PR #167)](https://github.com/C0dingViking/soen390-mini-capstone/pull/167)
- [US-6.3 (PR #171)](https://github.com/C0dingViking/soen390-mini-capstone/pull/171)
- [US-6.4 (PR #175)](https://github.com/C0dingViking/soen390-mini-capstone/pull/175)
- [US-6.5 (PR #168)](https://github.com/C0dingViking/soen390-mini-capstone/pull/168)
- [US-6.6 (PR#170)](https://github.com/C0dingViking/soen390-mini-capstone/pull/170)
- [US-6.7 (PR #164)](https://github.com/C0dingViking/soen390-mini-capstone/pull/164)
- [US-6.8 (PR #174)](https://github.com/C0dingViking/soen390-mini-capstone/pull/174)
- [US-6.9 (PR #165)](https://github.com/C0dingViking/soen390-mini-capstone/pull/165)

###  Improvements Based on Usability Testing

Based on both pilot and full-scale usability testing sessions, several key pain points were identified. 
The following actions were prioritized and implemented to improve usability, clarity, and overall user confidence.

#### Implemented Improvements

**1. Removed clickable building markers**  
Clickable markers were identified as a *major pain point*, often interfering with users trying to access building information.   
By removing their interactivity:
- We reduced accidental interactions and frustration  
- Improved task flow when navigating to information pages  
- Aligned with user expectations (markers created misleading affordance)

#### Before
<img src="./assets/clickable_markers.gif" width="20%"/>

#### After
<img src="./assets/no_clickable_markers.gif" width="20%"/>

---

**2. Improved search bar display text**  
Users were confused about whether they were searching for a location or a destination.   
Updating the placeholder text:
- Clarifies system functionality and reduces ambiguity  
- Improves learnability, especially for first-time users  
- Helps align the user’s mental model with the system

#### Before
<img src="./assets/Old_search_bar.jpg" width="20%"/>

#### After
<img src="./assets/new_search_bar.jpg" width="20%"/>

---

**3. Increased default size of the navigation drawer**  
Route details were described as “hidden” or difficult to access.  
Expanding the drawer:
- Improves visibility of important information  
- Reduces the need for extra interactions  
- Ensures critical navigation details are immediately accessible

#### Before
<img src="./assets/small_nav_drawer.gif" width="20%"/>

#### After
<img src="./assets/big_nav_drawer.gif" width="20%"/>

---

**4. Added error pop-ups for unexpected behavior**  
The app previously handled bugs silently, which confused users.   
Introducing clear pop-ups:
- Increases transparency and user trust  
- Provides feedback when something goes wrong  
- Helps users understand whether an issue is due to their actions or the system

#### Before
<img src="./assets/Snackbar_eg.jpg" width="20%"/>

> [!NOTE]  
> The before example is not an example of an error, but an example of the Snack Bar pop up that was used for errors.

#### After
<img src="./assets/new_error_popup.jpg" width="20%"/>

---

**5. Enabled selection of departure/arrival days and times**  
Users reported confusion and limitations around time selection.  
This update:
- Provides greater flexibility and control  
- Resolves ambiguity around scheduling 
- Aligns the app with user expectations from similar tools

#### Before
<img src="./assets/time_only_selector.gif" width="20%"/>

#### After
<img src="./assets/date_time_selector.gif" width="20%"/>

---

**6. Highlighted indoor destinations and arrival rooms**  
Users had difficulty identifying indoor destinations.  
By visually highlighting them:
- Improves spatial awareness and navigation clarity  
- Reduces cognitive load when interpreting maps  
- Makes indoor navigation more intuitive

#### Before
<img src="./assets/No_indoor_highlight.jpg" width="20%"/>

#### After
<img src="./assets/indoor_highlight.jpg" width="20%"/>

---

**7. Improved visibility of JMSB custom search card**  
The custom building card for the John Molson School of Business was not consistently appearing.  
Fixing this:
- Ensures consistency in search results  
- Reinforces user confidence in the search feature  
- Improves efficiency when locating key buildings

#### Before
<img src="./assets/no_jmsb.gif" width="20%"/>

#### After
<img src="./assets/jmsb.gif" width="20%"/>

---

**8. Redesigned campus toggle as a pill switch**  
Users struggled to understand the campus toggle.  
Changing it to a pill-style switch:
- Increases perceived affordance (it now clearly looks interactive)  
- Makes the current state more visible  
- Reduces confusion, especially for new users

#### Before
<img src="./assets/Old_campus_toggle.jpg" width="20%"/>

#### After
<img src="./assets/new_campus_toggle.jpg" width="20%" />

---

### Why Some Issues Were Not Addressed

While many issues were identified, not all were prioritized for this iteration. Decisions were based on impact, frequency, and development constraints.

**Previously addressed issues**
- Example: unclear indoor map icon
- This issue was addressed when making the apps UI match the one designed in the mockups

**Bugs instead of usability issues**
- Some detected issues were bugs that were not detected by the team, hence bug reports where opened and addressed for these issues.

**Lower-impact or edge-case issues**
- Examples: biking time showing “0 min”, minor UI clutter, or slight inconsistencies in wording  
- These issues did not significantly block task completion or user success  
- Addressing them would provide marginal gains compared to higher-priority fixes

**Feature-level improvements (out of scope)**
- Examples: full navigation (turn-by-turn), multiple route options, indoor-outdoor navigation integration  
- These require substantial design and development effort  
- They were identified as valuable but are better suited for future iterations rather than immediate fixes

**Platform-specific or less frequent issues**
- Examples: Android navigation bar overlap, rare navigation drawer bugs  
- While important, these were not consistently experienced across users  
- Prioritized behind issues affecting the majority of users

**Subjective or preference-based feedback**
- Examples: icon preferences, familiarity differences between users, expectations based on other apps  
- These varied significantly between users  
- Changes were only made when a clear usability issue (not preference) was identified

### Summary
The implemented changes focused on:
- Reducing confusion and ambiguity  
- Improving visibility and accessibility of key features  
- Increasing user control and feedback  

Lower-priority issues were deferred to ensure that the most impactful usability problems were addressed first, maximizing improvement within the given development scope.
