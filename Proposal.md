Group members: Claire Hopfensperger, Dana Clark, Marguerite Smith, and Mina Yang.
<br> 

## **Introduction:**
The project aims to develop a Barbie-themed pinball machine using Arduino Uno microcontroller board. This pinball machine will incorporate various features such as a display for scoring, flippers for gameplay control, a launcher for launching the ball, and an intricately designed playfield to provide an engaging gaming experience.

<br>

## **Objectives:**
- Design and implement a Barbie-themed pinball machine with Arduino Uno.
- Integrate a scoring display to track and showcase the player's score.
- Incorporate flippers for controlling the movement of the pinball.
- Develop a launcher mechanism to launch the pinball onto the playfield.
- Create an appealing playfield with interactive elements.

<br>

## **Proposed Implementation:**
The high-level goal of the game is to get as many points as possible with a limited number of balls, similar to skee-ball. Our game will have levels, and in order to advance to the next level, the player must hit a minimum point value, otherwise the game ends.

<br>

The field will consist of holes each correlating to a different point value. Under the play field, there will be sensors that track when balls fall through the holes. The launcher will constantly rotate back and forth between set angles and launch the ball when the player presses the launch button. There will be two flippers, one on each side of the launcher, that will flip up when the player presses the flipper buttons. The display will tie together all of the elements on the pinball machine. It will display the points collected, balls remaining, current level, and highest score/level reached.
<br><br>

### In-depth info on pinball elements:
- [Flippers wiki](https://github.com/marguerites20/PinballFlippers/wiki/Proposal)
- [Launcher wiki](https://github.com/danaeclark/Pinball-Launcher/wiki)
- [Field wiki](https://github.com/Yadouzi/Pinball_playfield/wiki/Pinball-Playfield-Wiki-Home)
- [Display wiki](https://github.com/clairehopfensperger/ECE484_Pinball_Display/wiki/Pinball-Display-Wiki)

<br>

## Pinball Game Process:
<ol>
<li>Player starts game</li>
<li>Level 1 starts</li>
<li>3 balls are released for player to set in launcher</li>
<li>Display updates to show points needed to reach next level and how many allotted balls the player has yet to launch</li>
<li>Player launches the balls and attempts to get them in the field holes</li>
<li>If a ball falls in a field hole, the correlating points are determined by sensing which hole the ball fell into</li>
<li>Display updates to show remaining points to reach next level and how many balls are left to launch</li>
<li>After all 3 balls are launched, if player satisfies point requirement, next level starts with higher point requirement to move on, repeat steps 3-8</li>
<li>After all 3 balls are launched, if player does not satisfy point requirement, game ends</li>
</ol>
<br>

## Pinball Design:

### Design V1:
<p align = "left">
<img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Machine/blob/main/Media/proposal_drawing.jpg" width = 400>
</p><br>

### Design V2:

<!--
<p align = "left">
<img src = "https://github.com/claairehopfensperger/ECE484_Pinball_Machine/blob/main/Media/proposal_drawing.jpg" width = 400>
</p><br>
-->