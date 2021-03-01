# *Game’s Title ‘s* TDD
* Date of Creation: 01/03/2021
* Latest update: *Date*
* Version: *Number*


## Index
* [Introduction](https://github.com/WillyTrek19/Project-19-2000/wiki/TDD-(Tech-Design-Document)#introduction)
* [Technical Goals](https://github.com/WillyTrek19/Project-19-2000/wiki/#technical-goals)
* [Technical Risks and Alternatives](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#technical-risks-and-alternatives)
* [External Tools to Develop](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#external-tools-to-develop)
* [Code Style Guidelines](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#code-style-guidelines)
* [Code Organization overview (UML)](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#code-organization-overview-uml)
* [Branch Workflow](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#branch-workflow)
* [Code Reviews](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#code-reviews)
* [Performance Budgets](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#performance-budgets)
* [Assets list](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#assets-list)
* [Hardware and Software Requirements](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#hardware-and-software-requirements)
* [Data Sharing](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#data-sharing)
* [Version list](https://github.com/WillyTrek19/Project-19-2000/wiki/_new#version-list)

## Introduction
### Game Summary
*Description of the game and its contents in 1-2 lines.*
### Platforms Supported
* PC

## Technical Goals
*List the experimental features your team wants to include in the game.*


## Technical Risks and Alternatives
|Risk								|Alternative			|
|---------------------------------------------------------------|-------------------------------|
|*Ex. The game goes extremely slow due to the scene manager*	|*N/A*				|
|								|				|

## External Tools to Develop
### Used Programs
|Program		|Functionality			|
|-----------------------|-------------------------------|
|*Ex. Photoshop*	|*Touch up 2D assets*		|
|			|				|

### External Libraries
|Library		|Functionality			|
|-----------------------|-------------------------------|
|*Ex. <cmath>*	|*Extra mathematic operations*		|
|			|				|

## Code Style Guidelines 

### Files and Directories Naming Conventions
  - Directories will be named using `TitleCase` : `Assets/Audio/Music`
  - Files will be named using `snake_case`: `main_title.png`
  
### Directories Organization:
  
* Files will be organized by context and usage in the game, all the assets that need to be loaded at the same time together.
* Use descriptive names for the files.
* Here an example, note that some assets require to be loaded all at once while other assets require to be loaded only at initialization (gui, font).
  
```
Assets/Audio/Fx/long_jump.wav
Assets/Audio/Music/main_theme.ogg
Assets/Screens/Logo/logo.png
Assets/Screens/Title/title.png
Assets/Screens/Gameplay/background.png
Assets/Characters/player.png
Assets/Characters/enemy_slime.png
Assets/Common/font_arial.ttf
Assets/GUI/gui.png
```

### Naming Conventions
Code element | Convention | Example
--- | :---: | ---
Defines | ALL_CAPS | `#define PLATFORM_DESKTOP`
Macros | ALL_CAPS | `#define MIN(a,b) (((a)<(b))?(a):(b))`
Variables | lowerCase | `int screenWidth = 0;`
Local variables | lowerCase | `Vector2 playerPosition;`
Global variables | lowerCase | `bool fullscreen = false;`
Constants | lowerCase | `const int maxValue = 8`
Pointers | MyType* pointer | `Texture2D* array;`
float values | always x.xf | `float value = 10.0f`
Operators | value1 * value2 | `int product = value * 6;`
Operators | value1 / value2 | `int division = value / 4;`
Operators | value1 + value2 | `int sum = value + 10;`
Operators | value1 - value2 | `int res = value - 5;`
Enum | TitleCase | `enum TextureFormat`
Enum members | ALL_CAPS | `UNCOMPRESSED_R8G8B8`
Struct | TitleCase | `struct Texture2D`
Struct members |lowerCase | `texture.id`
Functions | TitleCase | `InitWindow()`
Class | TitleCase | `class Player`
Class Fields | lowerCase | `Vector2 position`
Class Methods | TitleCase | `GetPosition()`
Ternary Operator | (condition)? result1 : result2 | `printf("Value is 0: %s", (value == 0)? "yes" : "no");`

 - Project uses aligned braces or curly brackets:
```c
void SomeFunction()
{
   // TODO: Do something here!
}
```
 - Project uses **TABS** instead of 4 spaces.
 - Trailing spaces MUST be avoided!

### Code Preferences
*Describe all the preferences and conventions applied to the code. (struct vs class, while vs for, if vs case, public variable vs. private variable, etc.)*

## Code Organization overview (UML)
*Insert an image of an UML where the inheritance relation between all classes is clear.*

## Branch Workflow
*Describe the branching policy (when to create a new branch, what type, how to create it, when should to merge, etc.) and insert a diagram of the branch workflow used in your team (optional).*

## Code Reviews
*What conventions and rules does your team follow to make a good review of the code?*


## Performance Budgets
*List the limitations related to performance that the project has.*

## Assets list
Name
|Name			|Type			|Picture		|
|-----------------------|-----------------------|-----------------------|
|*Ex. Chair*		|*2D object*		|*N/A*			|
|			|			|			|
	
## Hardware and Software Requirements
*Does the game require any specific software? If so, list the requirements.
Does the game require any specific hardware? If so, list the requirements.*

## Data Sharing
*What program does your team use to share data?
What program does your team use to deliver the game?*

## Version list
|Version		|Requirements/Goal									|
|-----------------------|---------------------------------------------------------------------------------------|
|*Ex. Beta Version*	|*All features of the game should be fully developed, with all the levels finished.	|
|			|											|