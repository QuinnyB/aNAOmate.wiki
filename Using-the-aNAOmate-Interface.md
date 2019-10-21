This page contains instructions for using the aNAomate web-based interface to control a NAO robot. 

Contents:
* [Movement](#movement)
* [Speech](#speech)
* [Combining Movement and Speech](#combining-movement-and-speech)
* [Input History](#input-history)
* [Pausing](#pausing)
* [Saving a Script](#saving-a-script)
* [Loading a Script](#loading-a-script)
* [Behavior Sidebar](#behavior-sidebar)

## Movement
You can make the robot move by typing the name of an installed behavior followed by a **semi-colon** into the input field and clicking **Submit** or pressing the **Enter** key. 

> Example: Typing `Hello_1;` will run that behavior (the robot does a waving motion).

<img src="https://user-images.githubusercontent.com/22296749/67133097-8e9e4100-f1c8-11e9-9a30-fad97f6c10b7.png">

You can also type part of the name of a behavior and aNAOmate will search for a likely match and run it.

> Example: By typing `Hello;`, aNAOmate will run `Hello_1;`

If there are multiple installed behaviors with a similar name (ex: `Happy_1`, `Happy_2`), you can type the full name of a behavior to run a specific one or you can just type `Happy;`, and aNAOmate will select one at random to run.

> Example: Typing `Happy;` will run either `Happy_1;` or `Happy_2;`

## Speech
You can make the robot talk by typing the text you want it to say into the input field and clicking **Submit** or pressing the **Enter** key.

> Example: `Hello my name is NAO`

<img src="https://user-images.githubusercontent.com/22296749/67176047-b686d380-f385-11e9-8a8c-473565b21551.png">


## Combining Movement and Speech
You can make the robot move and talk at the same time by first typing the name of an installed behavior (full or partial, as above) followed by a **semi-colon**, and then typing the text you'd like it to say. Then click the **Submit** button or press the **Enter** key to run the command.

> Example: `Happy; Hello my name is NAO`

<img src="https://user-images.githubusercontent.com/22296749/67176096-e8983580-f385-11e9-90ed-a87c05269f1a.png">

## Input History

The input history box displays all commands that have been submitted for the robot to execute. The most recently submitted command is always added to the bottom of the input history.
If commands are submitted more quickly than the robot can execute them, new commands will still be added to the input history. The command that is currently being executed by the robot will be highlighted in blue. When the robot finished executing a command it will move down to the next command that was submitted until it reaches the bottom or encounters a [`{pause}` command](#pausing).

## Pausing

You can make the robot pause the execution of commands by submitting the word 'pause' surrounded by curly-brackets, like this: `{pause}`

While paused, commands can still be submitted, which will go to the bottom of the input history, but no commands will be executed by the robot.

When you want to continue, click the green **Play** button. The robot will then resume executing commands normally, starting right where it left off.

## Saving a Script

You can save the list commands in the Input History to a text file by pressing the **Save** button at the top of the Input History display box. A dialog box will pop up and ask you to name the file, which will be automatically save to your **Downloads** folder.

## Loading a Script

You can load a saved script or a new script that you have created in a text file (.txt file extension) but pressing the **Load** button at the top of the Input History display box. This will load the list of commands in the text file into the Input History (with each line in the text file submitted as a separate command). However, the robot will _not_ start to execute the commands. To begin execution of the commands, press the green **Play** button. 

## Behavior Sidebar

Open the behavior sidebar by clicking the **Behaviors** button at the top-right of the screen, and expand the **Stand** sub-menu. You can then see a list of behaviors that are installed on the robot. Choose a behavior from the list by clicking on it. The behavior will show up in the input field. Finally, click the **submit** button to start executing the command.