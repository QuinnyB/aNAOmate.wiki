# Requirements
### Necessary
* Robot Speech
* Robot Gestures/Movements
* Wait for input/next
* Sleep/Wake
* Repeat `n` times
### Would Be Nice
* Time delay
* Branching behaviour based on input

# Use Cases
* User types/pastes in lines to input dialog, presses submit, the commands are parsed and sent to robot
* User loads a pre-made "script" from file and steps through it
* User saves a conversation to file
### Would Be Nice
* A loaded conversation could be parsed into a html GUI that they can interact with (would have to be built in js)

# Proposed Syntax
Inspired by MariNaoette project.

Basic idea:
* The main goal is for the language to allow you to rapidly control movement and speech of the robot
* More sophisticated control is possible, but less likely to be run live.

The most general syntax of a single input is: `{command=args} movement; line_to_say [repeat]`. The `movement; line_to_say` are the animation. 

`Commands` are parsed and matched to a predefined list, as are the `movements`. `line_to_say` is a string which is stripped of all non-alphanumeric characters (except for periods and commas), then converted to lowercase. `repeat` is an integer above `1` and below `20` (as a failsafe). A list of `inputs` is called a `script`, for instance:

```sh
Hello, how are you? 
Good thank you for asking.
```

Scripts can contain a list of multiple inputs.


### Animating 
By default, just submitting text will get the robot to say it:  
```
Input: `hello world`  
Output: The robot says "hello world"
```

Movements can be run using semi-colons:  
```
Input: `wave;`  
Output: The robot waves it's arm.
```

These two can be combined to get the robot to move and speak at the same time:  
```
Input: `wave; hello world`  
Output: The robot waves and says "hello world"
```

### Controlling
Brackets are used to indicate that the input should be repeated:   
Input:`[4]Very talented Prime Minister` OR `Very talented Prime Minister[4]`  
Output: The robot says "Very talented Prime Minister" four times.

Braces are used for indicating a command. Commands contain a single reserved `command` word. Some `commands` take arguments, and they are passed with the syntax `command=args`.  
Input: `{pause}I think water is overrated`  
Output: The robot waits until an input is received before saying "I think water is overrated"

# Commands
`{help}`  
A list of commands/actions will print out in the history  

`{rest}`  
The robot will go to rest/sleep mode  

`{wake}`  
The robot will wake up into animated life mode  

`{pause}`  
The robot will wait for input prior to animating or running the next line  

`{pause=3}`  
The robot will pause for 3 seconds prior to animating or running the next line  

`{shout}`  
The robot's volume changes to full

`{mute}`  
The robot's volume changes to 0

`{setVol= # }`  
The robot's volume changes to whatever # is (as a percent, i.e. "50"). If no params (`{setVol}`) default to 50%.

`{status}`  
Prints out(?) the current robot status to the history window

## Branching

An input can also be passed an optional branching follow-up.

```
input(branching)
{command=args} movement; line_to_say [repeat] (branching)
```

For instance, if you want to give input and then have two follow-up animations for the robot to perform, you might write a script as follows:

```
Hello, how are you? (1=good|2=oh no)
```

The robot will perform the animation saying the input `line_to_say` and then wait until the human user inputs one of two branch choices: `1` or `2`. Each branch would correspond with the animation after the equals sign. Multiple follow-up animations are separated by the `|` operator. 