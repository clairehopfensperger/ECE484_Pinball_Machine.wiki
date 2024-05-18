## Project Overview
For my group's Barbie pinball machine, I designed and made the display, created pinball game logic, established a way to communicate between the display and the game field, implemented ball drop detection on the field, and helped decorate the machine.
<br><br>

## Main Features
- SPI communication between display Arduino and game field Arduino
- Pinball game logic
- LCD screen that displays points needed to reach next level, player's current level, and time left for the game
- Ball drop detection using IR sensors
- Machine display made of acrylic and vinyl stickers
- Decorated machine with pink paper, assorted Barbie stickers, and gems.
<br>

This page includes an overview of all of the main features listed above, but to find more in-depth information on my design and development process for each part, visit the [Design Process](https://github.com/clairehopfensperger/ECE484_Pinball_Display/wiki/C.-Design-Process) page of this Wiki.
<br><br><br>

## SPI Communication Protocol

### What is SPI?
SPI (Serial Peripheral Interface) is a serial communication protocol that allows data to be sent and received simultaneously. SPI uses a "Parent" microcontroller and a "Child" microcontroller, and it requires one "Parent" and at least one "Child." SPI requires the microcontrollers to have clocks because it is synchronous serial communication. ([Source](https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial))
<br>

### How I Use SPI
By following this [tutorial](https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial), I was able to set up SPI communication between two Arduinos. I used one Arduino to control the display and a second Arduino to control the field. The display Arduino acts as the "Child" and the field Arduino acts as the "Parent." The "Parent" field Arduino sends how many points the player earns to the "Child" display Arduino, and the "Child" display Arduino controls the game logic and updates the LCD screen.
<br><br><br>

## Game Logic
The main goal of our pinball game is to get to as high of a level as you can before the timer runs out. The game starts on level 1, and the player needs to score 15 points in 60 seconds to advance to level two. As the player scores points, the goal points to reach the next level counts down. With each level advancement, the points requirement to move on to the next level resets and increases, and the timer gains seconds back. When the timer runs out, the game is over and the top level reached by the user is reported.
<br><br>

### Field Logic
There are four ways to gain points: 5-point hole, 20-point hole, 50-point hole, and 10-point photoresistor. If the ball falls into any of the holes or runs over the photoresistor, the corresponding point value is send from the "Parent" field Arduino to the "Child" display Arduino. The "Parent" field Arduino constantly checks for ball detection, and while doing so, it also spins a servo motor with a flower on top that can disrupt the ball's movement. If the ball rolls over the photoresistor, an LED next to it will light up, signaling detection.
<br>

### Display Logic
The "Child" display Arduino runs the majority of the game logic. This Arduino controls the LCD screen and updates it with how many points the player needs to reach the next level, what level they are on, and how much time they have left. If the player scores the goal amount of points to advance to the next level, the goal points is reset and increased, the level is increased, and the timer is increased. All of these updates are reflected on the LCD screen. When the player runs out of time, the game ends and the top level reached by the user is shown on the LCD screen. In order to play the game again, the "Child" display Arduino must be reset.
<br><br><br>

## LCD Screen
The LCD screen communicates information to the player. Its first message says `Welcome to Barbie Pinball!`, next it shows `LEVEL 1!!`, then it includes the main information of how many points the player needs to reach the next level (`Goal: #`), what level the player is current on (`LVL: #`), and how much time the player has to reach the next level (`Time: #`). If the player gets the goal points before the timer runs out, the player advances and the LCD shows what level the player advances to (`LEVEL #!!`) before returning to the main screen with all the information listed previously. When the timer runs out, the LCD displays `Game over! Top LVL: #` with the highest level the player reached.
<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/LCD_0.JPG" width = 600>
  <br>
  LCD Screen: Welcome message.
  <br><br>

  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/LCD_1.JPG" width = 600>
  <br>
  LCD Screen: Level announcement.
  <br><br>

  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/LCD_2_v1.JPG" width = 600>
  <br>
  LCD Screen: Main screen with game information.
  <br><br>

  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/LCD_3.JPG" width = 600>
  <br>
  LCD Screen: End game message with top level reached.
</p>
<br>

<br><br>

## Ball Drop Detection
Under each of the holes on the field is an IR sensor which is used to detect when the ball falls through. The IR sensors are active low, so they always return a 1 until they are triggered and then return a 0. The IR sensors were simple to set up as they only have three pins and connect directly to power, ground, and an Arduino digital pin. The IR sensor setup image below is from [here](https://circuitdigest.com/microcontroller-projects/interfacing-ir-sensor-module-with-arduino).
<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/IR-Sensor-With-Arduino-Circuit.png" width = 600>
  <br>
  IR sensor setup with Arduino.
</p>
<br>

## Machine Display
I designed a pinball machine display by using Autodesk Fusion, and I laser-cut it out of clear acrylic at Miami University's Makerspace. I taped pink construction paper to one side of the display and I placed vinyl Barbie stickers that I designed and cut out at the Makerspace on the opposite side of the display. The rectangle cut out in the middle is for the LCD.
<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/display_v3.JPG" width = 600>
  <br>
  Decorated Barbie pinball display.
</p>
<br>

## Decorated Pinball Machine
In order to fully convey the Barbie theme my group was going for, we decorated the exterior of the pinball machine using pink construction paper, the vinyl stickers I created at the Makerspace, pink pipe cleaners, pink gemstones from Dollar Tree, and a printed picture of the Barbie Dream House.
<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/setup_v2_0.JPG" height = 600>
  <br>
  Front view of the Barbie pinball machine.
  <br><br>

  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/setup_v2_1.JPG" height = 400>
  <br>
  Left view of the Barbie pinball machine.
  <br><br>

  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/setup_v2_2.JPG" height = 400>
  <br>
  Right view of the Barbie pinball machine.
</p>
<br>

___
### Next page: <a href="https://github.com/clairehopfensperger/ECE484_Pinball_Display/wiki/C.-Design-Process">C. Design Process</a>