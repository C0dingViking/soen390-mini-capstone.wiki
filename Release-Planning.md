# Sprint 1 Summary

## Sprint Retrospective

This sprint primarily focused on technical groundwork required to support future feature development, including architecture definition, project setup, and implementation of core infrastructure. As a result, no end-user-facing user stories were completed during this sprint.

Several developer tasks were completed as part of this work. These tasks were necessary to enable the implementation of upcoming features and are tracked internally as user stories with IDs following the format US-0.x.

|User Story ID|Planned USP|Status| Notes|
|:------|:----:|:------:|:--------------|
|||||

**Project Velocity after 1 sprint: 0**. No feature-related user stories were completed during this sprint. Consequently, the sprint velocity in terms of user story points is 0. The sprint was intentionally used to establish technical foundations required for future sprints.

### Keep Doing
- **Regular team meetings and open communication**  
  Weekly meetings (every Monday), along with additional meetings when needed, helped keep everyone aligned on priorities and expectations for the week.
- **Open communication on Discord**  
  Using Discord as a primary communication channel worked well for quick questions, updates, and coordination outside of meetings.

### Start Doing
- **Keeping meetings short and time-boxed**  
  Focus and energy tend to drop after about 45 minutes. In future sprints, we should aim to keep meetings within 45–60 minutes. Shorter meetings may also make it easier to meet more frequently when needed.
- **Assigning a meeting facilitator**  
  Designating someone (often the PM) to help keep discussions on track would improve meeting efficiency and reduce time spent on lower-priority topics.
- **Create Discord threads for reviews in the *reviews* channel**  
  Creating threads for individual reviews in Discord will ensure that comments and suggestions will not be lost within discussions for other reviews.

### Stop Doing
- **Letting discussions drift too far off-topic**  
  While meetings were generally productive, some discussions lasted longer than necessary. Actively refocusing on the agenda would help make better use of everyone’s time.
- **Using the improper Discord channels**  
  While communication was open and respectful in the Discord server, some discussions were not conducted in the proper channels. Using the proper channels would make it easier to find past conversations and questions in the server.

### Do More Of
- **Validating tools and infrastructure earlier**  
  For example, SonarQube was set up shortly after Sprint 1 due to an initial misunderstanding about the need to use the cloud version for public repositories. Clarifying such requirements earlier would help avoid small delays in the future.

### Do Less Of
- **Overloading single meetings with too many topics**  
  Instead of addressing everything in one long meeting, we should favor shorter sessions or follow-ups when appropriate.

### Action Items for Sprint 2
- Limit weekly meetings to **a maximum of one hour**, with the goal of gradually reducing them to **45 minutes**.
- Prefer shorter, focused meetings to allow for more frequent coordination if needed.
- Ensure sprint retrospectives are completed **before** meetings with the TA/Product Owner.

**Responsibility:**  
The entire team shares responsibility for these improvements, with the Project Manager having the final responsibility for keeping meetings focused and ending them on time.

## Burndown Chart
<p align="center">  
    <img width="60%" height="auto" alt="Sprint 1 burndown chart" src="https://github.com/user-attachments/assets/310618c8-6c2b-4343-8cfb-97be114cea9f" />
</p>

> The User Stories completed in this burndown chart are only dev related user stories.

# Sprint 2 Summary

## Sprint Retrospective

This sprint focused on setting up the core functionality of the mobile application, specifically the campus map and building outlines. Much of the work involved establishing the technical foundation required for future feature development.

|User Story ID|Planned USP|Status| Notes|
|:------|:----:|:------:|:--------------|
|US-1.1|5|Completed||
|US-1.2|3|Completed||
|US-1.3|2|Completed||
|US-1.4|3|Completed||
|US-1.5|5|Completed||
|US-2.1|3|Pushed to Sprint 3|PR was opened the day of the release's due date, but was not addressed in time to be merged|
|US-2.2|2|Pushed to Sprint 3|PR was opened the day prior to the release's due date, but was not addressed in time to be merged|
|Total|23|18||

**Sprint 2 velocity: 18** (18 of 23 story points were completed, 2 were pushed to the next sprint)

### Keep Doing
- **Regular team meetings and open communication**  
  Weekly meetings and additional check-ins when needed helped keep the team aligned.
- **Using Discord for ongoing communication**  
  Discord proved effective for coordination, quick questions, and updates.
- **Using threads to separate discussions**  
  Threads helped reduce clutter and made conversations easier to follow.
- **Keeping meetings within one hour**  
  Meetings stayed within the one-hour limit, improving focus and productivity.

### Start Doing
- **Actively managing issues in GitHub Projects**  
  Developers should consistently move their assigned issues to the correct columns to reflect their current status.
- **Generating and sharing Gantt charts**  
  Gantt charts should be created and shared with the entire team to clarify task order and dependencies, allowing better sprint planning and purposeful waiting on dependent tasks.
- **Sharing screens when discussing story points**  
  The team lead should share their screen during story point discussions so all members can clearly follow along.
- **Proactively notifying PR reviewers**  
  Developers should directly ping assigned reviewers outside of Discord threads to reduce delays caused by unnoticed review requests.

### Stop Doing
- **Waiting until near the end of the sprint to complete tasks**  
  Delaying work increases risk and reduces flexibility when issues arise.

### Do More Of
- **Following up on assigned tasks during the sprint**  
  Regular check-ins on task progress will help identify blockers earlier and reduce last-minute work.

### Do Less Of
- **Assuming tasks are progressing without verification**  
  Relying on updates in GitHub and brief check-ins will reduce uncertainty and misalignment.

### Action Items for Sprint 3
- **Regularly update issue status** in the GitHub Project.
- Create and share a **Gantt chart** outlining task order and dependencies.
- Set up a code formatter that would execute automatically to reduce formatting overhead.
- Add a **“Pending PO approval” column** to the GitHub Projects board.
- Encourage developers to **complete tasks earlier in the sprint**.
- Have the team lead **share their screen during story point discussions**.
- Require developers to **directly notify assigned PR reviewers** to reduce review delays.
- Continue keeping meetings **within one hour** and using Discord threads for discussions.

**Responsibility:**  
The entire team shares responsibility for implementing these improvements, with the Project Manager responsible for facilitating meetings, ensuring action items are followed, and maintaining overall sprint focus.

## Burndown Chart

<p align="center">
  <img width="60%" height="auto" alt="BurndownChart_Sprint2" src="https://github.com/user-attachments/assets/b11e5098-17a8-47e9-b177-c2b9aaa52cbf" />
</p>

# Sprint 3 Summary

## Sprint Retrospective

This sprint focused on implementing outdoor directions and the login functionality for the mobile application. Much of the work involved building the features that allow users to navigate between campus locations while securely accessing their accounts.

|User Story ID|Planned USP|Status| Notes|
|:------|:----:|:------:|:--------------|
|US-2.1|3|Completed||
|US-2.2|2|Completed||
|US-2.3|3|Completed||
|US-2.4|1|Completed||
|US-2.5|3|Completed||
|US-2.6|5|Pushed to Sprint 4|A [PR](https://github.com/C0dingViking/soen390-mini-capstone/pull/96) for the US was opened on the final day of the Sprint, but it was not resolved before the end of the sprint|
|US-3.1|8|Completed|Took longer than planned to completed due to difficulties setting up dependencies and testing|
|US-3.2|3|Pushed to Sprint 4|This US was blocked by 3.1, since 3.1 took so long, 3.2 was pushed back|
|Total|28|20||

**Sprint 3 Velocity: 20** (20 of 28 story points were completed, 2 US's were pushed to the next sprint)

### Keep Doing
- **Regular team meetings and open communication**  
  Weekly meetings and additional check-ins when needed helped keep the team aligned.
- **Generating and sharing Gantt charts**  
  This helps determine which User Stories needed to be completed first.
- **Starting work as soon as possible**  
  Starting to work on User Stories as soon as possible increased our velocity.


### Start Doing
- **Active progress reports**  
  Developers should report their daily or bi-daily progress on a task on discord. This will replace Scrum stand-ups that cannot be conducted do to the size of the team.
- **Assign all work to be completed**
  All issues (both user and dev stories) that are to be completed during the Sprint should be assigned before the start of the Sprint.

### Stop Doing
- **Minimizing the importance of dev stories**.
  Developers should stop pushing back dev stories just because they aren’t strictly in the requirements.

### Do More Of
-  **Simple daily follow-ups**  
  A brief daily message from each team member about what was completed that day can help keep everyone aligned and maintain visibility on progress.

### Do Less Of
- **Un-managed GitHub project issues**  
  Developers should ensure that issues on the GitHub project are actively managed, updated, and tracked, so that tasks don’t slip through the cracks.

### Action Items for Sprint 3
- **Send brief daily updates**  
  Each team member posts a short message about what they completed that day to keep everyone aligned.
- **Assign all dev and user stories before sprint start**  
  Ensure every task to be completed in the sprint is assigned in advance to avoid confusion and delays.
- **Actively manage GitHub project issues**  
  Developers should regularly update the status of issues, move them on the board, and close completed tasks to maintain project visibility.

**Responsibility:**  
The entire team shares responsibility for implementing these improvements.  
The Project Manager is specifically responsible for ensuring that all team members complete their daily check-ups, ideally around 7 PM each day.

## Burndown Chart
<p align="center">
<img width="60%" height="auto" alt="BurndownChart_Sprint3" src="https://github.com/user-attachments/assets/c7029887-5b3f-430a-9ff9-ca56af144faf" />
</p>

# Sprint 4 Summary

## Sprint Retrospective

This sprint focused on integrating users’ calendars to identify their upcoming classes and provide directions to them using outdoor navigation. Much of the work involved connecting schedule information with the app’s navigation features, as well as adding indoor maps for select buildings to support future indoor navigation capabilities.


|User Story ID|Planned USP|Status| Notes|
|:------|:----:|:------:|:--------------|
|US-2.6|5|Completed||
|US-2.7|1|Completed|Introduced into Sprint 4 to address feedback provided by the PO|
|US-2.8|1|Completed|Introduced into Sprint 4 to address feedback provided by the PO|
|US-3.2|3|Completed||
|US-3.3|3|Completed||
|US-3.4|2|Completed||
|US-4.1|13|Completed||
|US-4.2|8|Pushed to Sprint 5|US-4.1 took longer than planned hence 4.2 was pushed back|
|US-4.3|5|Pushed to Sprint 5|Blocked by US-4.2 which was pushed back|
|US-4.6|5|Completed|Was completed at the same time as 4.1 despite not being originally planned|
|Total|46|33|Might have over estimated the story points for some simpler tasks|

**Sprint 4 Velocity: 33** (33 of 46 story points were completed, 2 US's were pushed to the next sprint)

### Keep Doing
- **Regular team meetings and open communication**  
  Weekly meetings and additional check-ins when needed helped keep the team aligned.
- **Starting work as soon as possible**  
  Starting to work on User Stories as soon as possible increased our velocity.
- **Assigning dev stories before the sprint starts**  
  Assigning dev stories before the sprint starts helps ensure these tasks are not ignored.

### Do More Of
- **Active retrospective participation**  
  Developers should increase their participation as much as they can in the GitHub retrospective discussion to ensure the retrospectives are as complete as possible.
- **Active planning poker participation**
  Developers should contribute to the scoring of the tasks (unless explicitly unable) and not depend on others' judgement for scoring.

### Action Items for Sprint 5
- Start the retrospective discussion earlier in the sprint to enable active participation.
- Ensure all members of the team vote during planning poker sessions and explain why they were unable to vote if that was the case.

**Responsibility:**  
The entire team shares responsibility for implementing these improvements. However, the team lead has to ensure they are implemented in a timely manner. 

## Burndown Chart
<p align="center">
  <img width="60%" height="auto" alt="Burndown Chart Sprint4" src="https://github.com/user-attachments/assets/e1bad398-ea61-49bc-9054-3ba95833b6da" />
</p>

# Sprint 5 Summary

## Sprint Retrospective

This sprint focused on providing the core of the indoor navigation feature for both typical and accessibility reduced users. Further, the POI features were also completed during this sprint.

|User Story ID|Planned USP|Status|Notes|
|:------|:----:|:------:|:--------------|
|US-4.2|8|Completed|This task took longer than planned due to time management issues with midterms|
|US-4.3|5|Completed||
|US-5.1|3|Completed||
|US-5.2|2|Completed||
|Total|18|18||

**Sprint 5 Velocity: 18** (18 of 18 story points were completed)

### Keep Doing
- **Regular team meetings and open communication**  
  Weekly meetings and additional check-ins when needed helped keep the team aligned.
- **Starting work as soon as possible**  
  Starting to work on User Stories as soon as possible increased our velocity.
- **Assigning dev stories before the sprint starts**  
  Assigning dev stories before the sprint starts helps ensure these tasks are not ignored.

### Do More Of
- **Clarifying daily check-ups when no progress is reported**  
  When a team member has nothing to report during a daily check-up, they should explaining why and provide a time frame for expected progress.
  This would help keep everyone aligned and prevents work from stalling.
- **Following up on blocked tasks**  
  Team members should contact the assignee of a blocking task once its deadline is approaching to keep work moving.
  This will help ensure features are delivered on time.
- **Deferring non-critical functionality**  
  Creating development stories for features that were intentionally postponed to unblock other work helps reduce stress and maintain momentum.  
  This approach allows for higher-quality implementation later while ensuring core functionality is delivered on time, even if only partially.

### Stop Doing
- **Applying suggestions remotely**  
  Developers should not accept suggestion/commit suggestion provided during PRs remotely on GitHub since there is no guarantee that they are safe and complete.

### Action Items for Sprint 5
- Require team members with no progress during daily check-ups to explain why and set a target timeframe for completing the work.  
- Proactively follow up on blocked tasks by contacting the assignee of the blocking task before or once its deadline is reached.
- Reviewers should leave reminders and/or warnings when leaving code suggestions during reviews to ensure devs know not to blindly commit suggestions.

**Responsibility:**  
The entire team shares responsibility for implementing these improvements. 

## Burndown Chart

<p align="center">
  <img width="60%" height="auto" alt="Burndown Chart Sprint5" src="https://github.com/user-attachments/assets/63eed5d0-97ea-4279-afcc-673c0c76db05" />
</p>

# Sprint 6 Summary

## Sprint Retrospective

This Sprint focused on fixing usability issues detected during usability tests. This Sprint also focused on completing any missing requirements and fixing reported bugs.

|User Story ID|Planned USP|Status|Notes|
|:------|:----:|:------:|:--------------|
|US-4.7|3|Completed||
|US-6.1|2|Completed||
|US-6.2|1|Completed||
|US-6.3|2|Completed||
|US-6.4|3|Completed||
|US-6.5|5|Completed||
|US-6.6|2|Completed||
|US-6.7|2|Completed||
|US-6.8|1|Completed||
|US-6.9|2|Completed||
|US-6.10|5|Completed||
|Total|28|28||

**Sprint 5 Velocity: 28** (28 of 28 story points were completed)

> [!NOTE]
> Due to this being the last Sprint, the retrospective will be focused on examining what was properly done during the Sprint and what lessons can be useful for future projects

## What Was Properly Done
- **Open communication**  
  Having open channels of communication through discord helped keep the team on track. 
- **Completing work on time**
  Completing work as early as possible reduced stress and allowed better work to be completed.
- **Removed This Sprint’s Team Meeting**
  Removing the unnecessary team meeting decreased the team's fatigue and provided team members with more time to work.

## Lessons for Future Projects
- **Requirement analysis and prioritization**
  Completing a proper requirement analysis at the beginning of the project and when new requirements are discovered would provide the team with a better understanding of the project's scope and help establish a clearer priority between user stories and epics.
- **Importance of code reviews**
  Maintaining a high level of attention to detail during code reviews, by carefully reviewing code and testing features on devices, helped the team identify issues early and provide meaningful feedback, resulting in higher quality deliverables.
- **Task organization and estimation**
  Organizing tasks by feature and assigning weights to user stories helped the team better understand the scope of work and coordinate responsibilities effectively. This approach provided clearer time estimates and enabled a more balanced distribution of work among team members.


## Burndown Chart

<p align="center">
  <img width="60%" height="auto" alt="Burndown Chart Sprint6" src="https://github.com/user-attachments/assets/d89ccdd2-6a38-4d10-8464-54a2823e9379" />
</p>
