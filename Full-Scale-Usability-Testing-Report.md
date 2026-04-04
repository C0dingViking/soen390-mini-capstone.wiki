# Full Scale Usability Tests

## Overall Review

|Participant Nb.|Easibility Rating|Interface Clarity Rating|Satisfaction Rating|
|:--|:--|:--|:--|
|1|5|5|5|
|2|3|4|4|
|3|4|4|5|
|4|4|5|5|
|5|3|4|4|
|6|4|4|4|
|7|4|5|4|
|**Avg**|3.86|4.43|4.43|

### Pain Points

- Android navigation bar hides waiting time for Concordia shuttle
- Android navigation bar covers part of the current location and campus toggle buttons (still usable)
- Different suggested departure times makes it confusing -> user does not know which one is the right one
- Slight difficulty understanding the indoor map button -> maybe we should change the icon? Add an extra option in the hamburger menu? Change button to be text instead of icon?
  - Icon was not widely recognized as meaning *indoor maps*
  - Older users recognize the indoor map icon
- Cannot select H910 (bathroom)
- Bizarre bug with the navigation drawer snapping to the top of the page and gets stuck there, swiping does not bring it down -> android back button brings it down
- Biking instructions can be at 0min if very short -> change does to seconds (if possible) (does not majorly impact usability but it was detected by a user hence it could decrease user confidence)
- Inconsistency => Transit provides steps and says how long to walk, shuttle does not -> could lead to decrease in confidence
- Resetting the navigation does not update the arrival time to show a change in time (e.g. @25:46 in Ethan's session)
- Green metro line being blue can be confused for the metro's blue line
- UI gets cluttered with a lot of different things (keyboard, search bar, navigation drawer) -> could minimize navigation drawer whenever user clicks on something else
- Clear start or destination with 'x' clears both options
- A user experienced a bug where the app would continuously return to the current location without selecting the button for that => i think it is caused by the app refreshing the camera when the position changes since the user's position seems to hop around a little bit
- Some users find the clock unclear, being able to scroll for time selection or manually enter a time via the keyboard
- Users assumed they are logged in since the app does not prompt them to log in
- Floor changing icon can be clarified but most users understand it quickly 

### Note Worthy Things

- Familiarity with Google Maps makes using the app easier
- Step by step navigation would be a nice feature => increases usability
- Could clarify that the toggle button for campuses is toggleable -> maybe making it more like a switch would increase perceived affordance
  - Showing current campus is a little unclear -> clicking SGW would expect to bring you to SGW
  - Non-Concordia users could not tell the difference between SGW and LOY, they had to rely on the bottom left indicator
- Searching for *JSMB* does not provide the custom supported building card as an option
- Clicking the markers should bring to building information page -> they give perceived affordance that that is what should happen
- Button to swap start location and destination would be useful
- Pressing logo could navigate to main map
- Being able to start indoor directions from outdoor map could increase usability (i.e. Less steps to preform common a task)
- Nicely structured directions -> enjoyable for user
- JMSB building search card would need to show up more often (JSMB or John Molson School of  Business does not bring up the custom search card)
- Showing opening hours of a building at the same place as the navigation would be nice -> upgrades IA
- Show two shuttles instead of just one -> provides more info but changing departure time could be enough
- Showing specific time at which shuttle should pass would be beneficial to users
- Have the indoor map be more zoomed in from the start could increase clarity


## Metrics

> [!NOTE]
> Error rate is calculated as $\frac{\text{Nb of errors}}{\text{Nb of expected steps}} \times 100$

### Participant 1

|Task Nb.|Completed w/out error|Error Rate (%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|16|
|2|Y|0|7|
|3|Y|0|19|
|4|N|33|60|
|5|Y|0|8|
|6|Y|0|25|
|7|Y|0|31|
|8|Y|0|35|
|9|Y|0|26|

Success Rate = $\frac{8}{9} \times 100 \approx 88.89\%$

Average Error Rate = $\frac{33}{9} \approx 3.67\%$

### Participant 2

|Task Nb.|Completed w/out error|Error Rate(%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|10|
|2|-|-|-|
|3|Y|0|11|
|4|N|66|62|
|5|Y|0|30|
|6|N|50|85|
|7|Y|0|21|
|8|N|20|38|
|9|Y|0|58| 

> Task 2 was not completed properly due to unclear instructions

Success Rate = $\frac{5}{8} \times 100 = 62.5\%$

Average Error Rate = $\frac{66+50+20}{8} = 17\%$

### Participant 3

|Task Nb.|Completed w/out error|Error Rate(%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|53|
|2|Y|0|5|
|3|-|-|-|
|4|Y|0|13|
|5|Y|0|18|
|6|-|-|-|
|7|N|25|57|
|8|Y|0|9|
|9|Y|0|15|

> Tasks 3 and 6 were not completed properly due to misunderstanding the instructions (inattentive user)

Success Rate = $\frac{6}{7} \times 100 \approx 85.71\%$

Average Error Rate = $\frac{25}{7} \approx 3.57\%$

### Participant 4

|Task Nb.|Completed w/out error|Error Rate(%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|43|
|2|Y|0|50|
|3|Y|0|21|
|4|N|66|65|
|5|Y|0|28|
|6|N|1|81|
|7|Y|0|22|
|8|-|-|-|
|9|Y|0|13|

> Screen was not recorded for task 8

Success Rate = $\frac{7}{8} \times 100 = 87.5\%$

Average Error Rate = $\frac{66}{8} = 8.25\%$

### Participant 5

|Task Nb.|Completed w/out error|Error Rate(%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|34|
|2|Y|0|69|
|3|Y|0|17|
|4|N|100|41|
|5|Y|0|25|
|6|N|25|99|
|7|N|25|66|
|8|N|20|37|
|9|N|0|16|

> user was assisted by someone with prior experience with our app
> therefore, the results from this session must be taken with a grain of salt

Success Rate = $\frac{4}{9} \times 100 \approx 44.44 \%$

Average Error Rate = $\frac{100 + 25 + 25 + 20}{9} \approx 18.89\%$

### Participant 6

|Task Nb.|Completed w/out error|Error Rate(%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|36|
|2|Y|0|27|
|3|Y|0|35|
|4|N|33|81|
|5|Y|0|22|
|6|N|25|47|
|7|Y|0|29|
|8|Y|0|13|
|9|Y|0|12|

Success Rate = $\frac{7}{9} \times 100 \approx 77.78\%$

Average Error Rate = $\frac{33 + 25}{9} \approx 6.44\%$


### Participant 7

|Task Nb.|Completed w/out error|Error Rate(%)|Time Spent (seconds)|
|:--|:--|:--|:--|
|1|Y|0|142|1,26
|2|Y|0|34|
|3|Y|0|58|
|4|N|166|312|
|5|N|33|60|
|6|Y|0|68|
|7|N|25|85|
|8|Y|0|119|
|9|Y|0|13|

Success Rate = $\frac{6}{9} \times 100 \approx 66.67\%$

Average Error Rate = $\frac{166 + 33 + 25}{9} \approx 24.89 \%$
