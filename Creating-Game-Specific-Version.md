## Setup inputs for Match Scouting
- Create any custom input views
- Add inputs to:
 - fragment_auto.xml
 - fragment_teleop.xml
 - fragment_endgame.xml

## Setup inputs for Super Scouting
- Create any custom input views
- Determine what qualitative inputs there should be (speed, control, torque, etc)
- Add fragment for game specific inputs

## Setups inputs for Pit Scouting
- Add any game specific inputs to fragment_miscellaneous.xml

## Setup Team View
- Visual Fragment (fragment_visuals.xml)
 - Create any charts
 - Create any custom views
- Pit Data Fragment (fragment_pit_data.xml)
 - Add any data from the game specific inputs on the miscellaneous fragment
- Match Data Fragment (fragment_match_data.xml)
 - Add all the tables for viewing the match data

## Setup Match View
- Add all the highlights for individual teams
- Add all the calculations needed to predict score

## Setup Event View
- Add all the main dropdown items to Constants.java
- Add all the secondary dropdown items to Constants.java
- Add all chart creations for each secondary item

