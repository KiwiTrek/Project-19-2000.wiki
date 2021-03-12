# Index
* [Introduction](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#introduction)
* [Workflow](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#workflow)
* [Milestones Delivery Protocol](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#milestones-delivery-protocol)
* [Bug & Glitch detection](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#bug--glitch-detection)
  + [Bug Report Template](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#bug-report-template)
  + [Bug Labels](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#bug-labels)
* [Process for Quality Testing](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#process-for-quality-testing)
  + [Playtesting sessions](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#playtesting-sessions)
  + [Issue Solving Process](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#issue-solving-process)
* [Software Used](https://github.com/WillyTrek19/Project-19-2000/wiki/QA-Workflow#software-used)






# Introduction
Throughout most of the week before each delivery, there's going to be a week dedicated to Quality Assurance. To deliver what we'd believed to be a good product, our workflow will be the following:






# Workflow
For our project workflow to work properly, we have defined three weeks to QA sessions. In them, the QA Lead runs all the responsibilities of the development, being the one who decides whether to keep advancing on new code or staying cautious and fixing correctly the remaining issues. We use Github projects for organising and sorting out any incoming issue. The QA Lead has decided to divide the Github project into four different blocks:
![Workflow Github Projects](https://github.com/WillyTrek19/Project-19-2000/blob/master/docs/Wiki%20Resources/Workflow%20Github%20Projects.JPG?raw=true)
* **Issue List:** For each incoming issue, the QA Lead will be responsible for classifying it and sorting them out on this block.
* **Fixing:** An issue is moved here if some developer is working on it at the time.
* **Testing:** When the coders finished their attempt on fixing an issue, QA checkers will test it at the maximum level and decide whether or not is finally fixed.
* **Works correctly:** An issue moved here means that it's finally tested and gone fixed.

It has to be remarked that the QA Lead / Manager is the only one who manages and has responsibility for the QA workflow. Simply due to a fact, this keeps track of everyone, instead of having multiple projects to work on.

The QA Lead will have to classify and categorize the types of issues, sorting them out by the level of severity of the problem.





# Milestones Delivery Protocol
In this part of the QA Document, we will explain details about the procedure of delivering the milestones. As explained in the Production Plan, following the [General Plan of Work](https://github.com/WillyTrek19/Project-19-2000/wiki/Production-Plan#general-plan-of-work), our plan is to have three weeks each of them one week before the three deadlines to upload the builds.
* **Vertical Slice, April 18th:** By this day, our plan is to have delivered the 0.5 version of the game. It does include the following features:
  + General:
    - Game resolution of 1280x720px at 60 fps, supporting windowed and fullscreen mode
    - Maximum memory usage of 256MB
    - GOD Mode implemented by pressing F10 (fly, invulnerable, debug mode)
    - Turn-based combat system implemented
    - Town map implemented with three different locations/buildings to visit
    - 2 playable characters implemented
    - 3 NPC characters implemented
    - 4 dialogues with branching with NPC characters
    - 3 types of enemies with different stats each one
  + Art: 
    - Custom team logo with a little animation
    - Custom title game with a little animation
  + Audio:
    - SFX for the logo screen
    - SFX for the title screen
    - SFX for the UI buttons feedback
    - Music track specific for the title, menu and gameplay
    - Music effects (fade-in, fade-out)
    - Lower and higher volume on the pause menu
  + UI/GUI:
    - Main game menu, with a custom font with the following features: _START - CONTINUE - OPTIONS - EXIT_
    - Pause menu implemented
    - Combat menu for the player
  + Input: 
    - Keyboard and Gamepad supported
* **Alpha, May 16th:** By this day, our plan is to have delivered the 0.8 version of the game. It does include the following features:
  + General:
    - Screens and battle transitions
    - Dungeon map with at least three puzzles to be solved
    - Implement 6 types of items to collect
    - Implement at least 3 types of quests
  + Art: 
    - Animated logo in/out
    - Title animation with eases
    - Custom victory and game over screens
  + Audio:
    - Sound feedback for buttons and sliders
    - Music track specific for all screens
    - At least a minimum of 10 SFX
    - At least a minimum of 10 player and enemies SFX
  + UI/GUI:
    - All controls must support multiple states: _NORMAL, HOVER/SELECTED, PRESSED, DISABLED_
    - Basic game config options implemented with a custom font
    - Config options: Graphics: Full-Screen mode selection
    - Config options: Graphics: VSync enabled
    - Config options: Audio: Music volume slider
    - Config options: Audio: Fx sounds volume slider
    - Implement a minimal inventory system, with _Character Stats and Inventory Items_
  + Input: 
  + Build:
    - Github Actions automated builds
    - Assets/Resources loaded from one or multiple ZIP files
* **Gold, June 3rd:** By this day, our plan is to have delivered the 1.0 version of the game. It does include the following features:
  + General:
    - Game Webpage: Using Github Pages
    - Game Trailer: A short trailer (~2 minutes) to sell the game and show key features with gameplay included.
  + Art: 
    - Animated menu, responsive with visual feedback
  + Audio:
    - Pause menu with an in/out animation with audio feedback
  + UI/GUI:
    - All controls and menus must be animated
    - Animated menu, responsive with visual feedback
    - Config options: Controls: Gamepad configuration
    - Pause menu with an in/out animation with audio feedback
    - Allowing items selection at the inventory menu and items usable (such as potions)
    - Game over and Winning screen with more options: _CONTINUE, RETURN to TITLE_
  + Input: 
  + Build:
    - Game installer with custom game icon, executable properties (metadata)

All these task lists are organised in weeks in our Github Projects:

![Github Projects General Board](https://github.com/WillyTrek19/Project-19-2000/blob/master/docs/Wiki%20Resources/Github%20Projects%20General%20Board.JPG?raw=true)

We will base our work on that. When a programmer takes a milestone from the ToDo's board to the In progress one, he takes into account that the milestone should be delivered as sooner as possible, if not talk with the rest of the team looking for help. If finished the week and there are some milestone lefts, they are trespassed to the following one. Whereas if all the work is finished before the week ends, we will advance a little bit of work.
  


# Bug & Glitch detection
Any bug or issue that testers encounter at any time, should be reported in Github Issues. It's as simple as clicking on _New Issue_, and opening and filling the bug report template.
## Bug Report Template
First of all, the title should be written. Internally, we have determined some types of bugs, such as _Art, Audio, Player, Enemies, UI, Scene, Rendering, Other_. After all, the template must be filled in order to classify and define the bug properly. We have used the following process:
![Bug Report Template](https://github.com/WillyTrek19/Project-19-2000/blob/master/docs/Wiki%20Resources/Bug%20Report%20Template.JPG?raw=true)
 * **Bug severity:** A intensity meter to define the priority taken by the team to fix defined bugs.
 * **Bug description/reproduction step by step:** An ordered list with the process to reproduce the defined bug.
 * **What might be occurring? Any possible solution?** An open question in which the tester may think about a possible solution or just where will the problem be in.
 * **Any extra useful content?** If the tester had any extra information about the bug, should be defined here.
## Bug labels
For each of the issues, the QA lead will assign one label to determine the priority for the team to work in. The labels are the following ones:

![QA Bug Report Labels](https://github.com/WillyTrek19/Project-19-2000/blob/master/docs/Wiki%20Resources/QA%20Bug%20Report%20Labels.JPG?raw=true)
 * **CRUCIAL:** If an issue is marked as **CRUCIAL** by the QA Lead, it takes more importance and priority to respect any other work. The issue has to be solved immediately.
 * **HIGH PRIORITY:** An issue marked as **HIGH PRIORITY** refers to a bug, with higher importance than the rest of them. It should be treated firstly on the QA weeks.
 * **BUG:** As the testers find non-several issues, the QA Lead will mark them with the **BUG** label. That means that it will be treated, with its level of importance, in the QA weeks.
 * **Fixed / Testing:** This label means that a solution to a bug has been tried, but it is still pending to be tested. When the process is finally over, the issue gets closed.
 * **Not valid:** An issue tagged as **Not valid** means that the issue has no consideration to the team. It means that it does not follow the bug report format, or the explanations are not clear enough.
 * **Duplicated:** As there is the possibility to have many testers in the team, we consider that few of us encounter the same exact issue. If done, the QA Lead indicates the less explanatory issue as **Duplicated**.
 * **+ Info needed:** When an issue is marked as **+ Info needed** by the QA Lead, means that extra information has to be delivered in a clearer and understanding way.

For each Quality Assistance week assigned, the QA Lead will review and describe to the rest of the team the remaining issues. The team will decide whether _Fixed, Not valid and +info needed_ issues will be closed, or they will keep open for the future to be fixed. For those bugs marked as _CRUCIAL, HIGH PRIORITY and BUG_, the team will decide the priority list.




# Process for Quality Testing
This part of the QA Document will summarise the process to perform successfully the Testings Sessions. Goes from the explanation of our future Playtesting sessions, and an Issue solving process.
## Playtesting sessions
We have established three QA session weeks, all of them a week before the deadlines provided by the university. Our idea is to have finished the build right before the QA week starts, as we will have more time to polish and fix the corresponding bugs encountered by the testers. When coders finally upload the definitive deliverable release, the QA Lead starts immediately the Playtesting Sessions. He will firstly review the build, by performing personal Playtesting. After that, the QA Lead will determine how many testers will be needed and estimate how much effort of the coders is demanded. For each bug, the tester will immediately open a Github Issue using the Bug Reporter Template and fulfil its description. When finishing each day hours, the QA Lead will classify each issue by its relevance and severity. Finally, he will start the Issues Solving Process.

Outside of QA weeks, our Quality Assurance Lead will keep in touch with coders every day in order not to lose the point of developing correctly. Communication between coders and testers is crucial for the development process to success.

The objective of these weeks is nothing more than polishing the game itself and fixing any little detail and bug that testers may encounter. The point of these is to maintain the communication and link between coders and testers, as a good performance in the team by every single role will have more probabilities of success.

## Issue Solving Process
When finally finished each Playtesting Session, the QA Lead will review all of the Github Issues opened. He will classify all of them, creating a priority list itself for the coders to be solved. If some issues are fixed and tested, he should be the one who closes them. He will be in charge of the communication between the remaining bugs, testers and coders. If a crucial or high priority issue occurs, he is the one who gets the team together and discusses with everyone the problem, displaying the rest of the priorities of the issues in order to keep the complete team working. He will estimate and assign each issue to one or more team members to solve it.






# Software Used
All tools and software used for Quality Assurance are under Github Issues. From reporting a bug with its internal properties to the QA Lead to decide whether it's crucial for the development of the game, or a simple Bug to work on it.

For Milestones Delivery and sprint weeks, we use an internal feature of Github Projects.
