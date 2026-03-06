# Pilot Usability Test Session

- distributed via Lookback
- app distributed via Firebase for easier downloads

## Usability Tests Review

|Participant Nb.| Overall Experience w/ Usability Tests Rating|Clarity of Instructions Rating|
|:--|:--|:--|
|1|4|4|
|2|4|4|
|3|4|4|
|4|2|3|

### Pain Points

- Multiple links make it difficult for users to set up due to back and forth
> Sadly this is unavoidable, but links can be collected in a single area
- Specify if user needs to set a custom departure and/or arrival time
- Some instructions are a little ambiguous and up to interpretation. If this is not the goal, it may lead to confusion.
- Instructions are designed with Concordia students in mind -> makes it difficult for non-Concordia students to understand the instructions

### Note Worthy Things

- Concordia students have an easier time understanding the instructions since they often include building names and they are familiar with them

> [!NOTE]
> This could be addressed by adding both the full name of the building, it's code and the campus code it is located in.
> If the campus code is added, then they should be specified in the scenario to ensure non-Concordia users know what they mean to decrease confusion

## Application Review

|Participant Nb.|Easibility Rating|Satisfaction Rating|
|:--|:--|:--|
|1|5|3|
|2|5|5|
|3|3|3|
|4|2|2|

### Pain Points

- Not clear for every user that searching for a location is searching for a destination
- When departure time is set, cannot use walking nor biking mode
- cannot set departure/arrival day
- **Clickable markers get in the way** when trying to access the information page of buildings
> [!IMPORTANT]
> **Clickable Markers**  
> Massive pain point for some users
- Arrival time when specifying an arrival time is not correct (for public transit)
- Search bar clears too easily
- The route details are a little hidden -> the drawer should open up more so that users can see them after selecting a destination
- For shuttle, the walk time to the shuttle is not specified which could make arriving on time difficult
> this makes it confusing when selecting the shuttle as a means of transportation
- Directions can be hidden by android nav bar -> make the drawer bigger (give it padding at the bottom or hide nav bar)
- Use different language for departure time, one says *leave at* the other says *suggested departure* and both give different times
- keyboard gets in the way and needs to be swiped away for user to access the app properly
- selecting arrival time does not specify the day -> confusion
- the app silently handles bugs -> show clear pop-ups to the user indicating a bug/unexpected behaviour happened

### Note Worthy Things

- App is enjoyable for people who have familiarity w/ other public transit applications (like Chrono)
- App is similar to Google maps -> users familiar w/ Google maps would have an easier on-boarding process
- Some users raised the point that an elderly person might find the application difficult to use -> should investigate
- Not having navigation (only steps) is a little confusing for users who expect navigation like Google maps
- Information page is difficult to find, not clear that clicking on the building leads to it -> adding an extra btn in the hamburger menu to allow users to find the information page might be beneficial.
- Giving route options to users might be useful since some users who are more familiar with a means of transportation might disagree with the suggested route
- suggested using the colors of the metro lines to standardize w/ other apps like google maps
- 
## Metrics

> [!IMPORTANT]
> **Error Rate Formula**  
> Error rate was calculated as $\frac{\text{Nb. Errors}}{\text{Nb. Expected Steps}} \times 100$.  
> This shows how error-prone a task is.

### Participant Nb. 1

|Task Nb.|Completed w/out Error|Error Rate|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|-|-|-|
|2|N|33%|79|
|3|N|33%|56|
|4|Y|0%|31|
|5|N|25%|48|
|6|Y|0%|51|

> [!NOTE] 
> **Empty  Task 1 Field**  
> The user completed task 1 before starting the recording

Success Rate = $\frac{2}{5} \times 100 = 40$%

Average Error Rate = $\frac{33+33+0+25+0}{5} = 18.2$%

### Participant Nb. 2

|Task Nb.|Completed w/out error|Error Rate|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0%|66|
|2|Y|0%|19|
|3|Y|0%|43|
|4|Y|0%|21|
|5|Y|0%|53|
|6|Y|0%|74|

Success Rate = $\frac{6}{6} \times 100 = 100$%

Average Error Rate = $\frac{0}{6} = 0$%

> [!NOTE] 
> **Error Counting**  
> Some errors were not counted as they were mistakes following the instructions for the usability tests. Once the instructions were properly understood, no mistakes were made.

### Participant Nb. 3

|Task Nb.|Completed w/out error|Error Rate|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0%|98|
|2|Y|0%|16|
|3|N|66%|41|
|4|Y|0%|25|
|5|N|25%|103|
|6|Y|0%|61|

Success Rate = $\frac{4}{6} \times 100 = 66$%

Average Error Rate = $\frac{66 + 25}{6} = 15.167$%

### Participant Nb. 4

|Task Nb.|Completed w/out error|Error Rate|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0%|53|
|2|N|33%|68|
|3|N|133%|57|
|4|-|-|-|
|5|-|-|-|
|6|-|-|-|

> [!NOTE] 
> **Empty Fields**  
> The user had unexpected bugs while completing the usability tests, hence some tasks could not be completed

Success Rate = $\frac{1}{3} \times 100 = 33$%  

Average Error Rate = $\frac{33 + 133}{3} = 55.33$%