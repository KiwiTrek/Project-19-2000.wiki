# Index
* [Introduction](#introduction)
  * [Game Summary](#game-summary)
* [Technical Goals](#technical-goals)
* [Technical Risks and Solutions](#technical-risks-and-solutions)
* [External Tools to Develop](#external-tools-to-develop)
  * [Used Programs](#used-programs)
  * [External Libraries](#external-libraries)
* [Technical Guidelines](#technical-guidelines)
  * [Files and Directories Naming Conventions](#files-and-directories-naming-conventions)
    * [Assets Format](#assets-format)
    * [Directories Organization](#directories-organization)
  * [Code Naming Conventions](#code-naming-conventions)
  * [Code Preferences](#code-preferences)
* [Branch Workflow](#branch-workflow)
* [Code Reviews](#code-reviews)
* [Performance Budgets](#performance-budgets)
* [Data Sharing](#data-sharing)
* [Version List](#version-list)


# Introduction
## Game Summary
This is a classical turn-based RPG game that tries to tackle the internal struggles of a young adult questioning whether he should take the decision of taking his own life or start anew by remembering his past life.
### Platforms Supported: PC

# Technical Goals
From a technical standpoint, our game doesn't aim to be really innovative. Rather than showing off a new technology that's not been seen ever before, we want to tell a story and give a small yet impactful sensation to our audience. However, our team is not familiar with making games from this genre, so instead of innovating, we aim to learn how to make:
- A turn-based combat system
- A proper dialogue branching
- An inventory system

# Technical Risks and Solutions
| Risk								 | Solutions			                                              |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Saving & Loading gets corrupted/slow/too difficult to manage	 | Use another library such as the default text managing tools included in VS |
| Time control & performance can't get regulated	         | Use VSync			                                              |
| RAM exceeds the maximum needed				 | Reduce the amount of assets used at the same time                          |
| Some of our programs don't work properly (such as VS)		 | Make use of the virtual machines provided                                  |

# External Tools to Develop
## Used Programs
| Program		  | Functionality		         |
| ----------------------- | ------------------------------------ |
| Photoshop		  | Create & edit 2D assets	         |
| Illustrator		  | Create & edit text-based assets      |
| Visual Studio		  | Coding & Debugging		         |
| FL Studio		  | Create audio assets		         |
| Adobe Audition/Audacity | Edit audio assets		         |
| Sony Vegas/VSDC         | Create & edit video assets           |
| Tiled			  | Create 2D tile-based maps	         |
| Aseprite		  | Creation of pixel art-based assets   |


## External Libraries
| Library		            | Functionality		                                    	                  |
| --------------------------------- | ----------------------------------------------------------------------------------- |
| SDL2		                    | Provide low level access to audio, keyboard, mouse, joystick, and graphics hardware |
| SDL2 Image	                    | Image file loading as SDL surfaces and textures                                     |
| SDL2 Mixer	                    | Sample multi-channel 16 bit stereo audio mixer                                      |
| zlib		                    | Data compression				                                          |
| (Various file-specific libraries) | Data interpretation and loading                                                     |
| PugiXml                           | XML-File managing                                                                   |


# Technical Guidelines 
## Files and Directories Naming Conventions
  - Directories will be named using `TitleCase` : `Assets/Audio/Music`
  - Files will be named using `snake_case`: `main_title.png`

### Assets Format
  - Images (Tilesets, spritesheets, logos...):
    - **.png**
    - Sizes:
      - 1 tile = 64x64 px
      - Characters < Tile
    - Pipeline:
      1. Create a Photoshop file from image
      2. Edit the image accordingly
      3. Save the Photoshop file (in case we need to edit the same image in the future)
      4. Save the resulting image
  - Video Files (if used):
    - **.mp4**
    - Pipeline:
      1. Create a Sony Vegas or VSDC file from video clips
      2. Edit the video clips accordingly
      3. Save the Sony Vegas or VSDC file (in case we need to edit the same video clips in the future)
      4. Render the resulting video
  - Audio Files:
    - Music: **.ogg**
    - SFX: **.wav**
    - Pipeline:
      1. Create a FL Studio, Adobe Audition or Audacity file from audio clips or create them
      2. Edit the audio clips accordingly
      3. Save the FL Studio, Adobe Audition or Audacity file (in case we need to edit the same audio clips in the future)
      4. Save the resulting audio
  - Font Files:
    - **.ttf/.png**
    - Pipeline (in case of .png):
      1. Create a Illustrator or Photoshop file from image
      2. Edit the image accordingly
      3. Save the Illustrator or Photoshop file (in case we need to edit the same image in the future)
      4. Save the resulting image
  
### Directories Organization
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

## Code Naming Conventions
| Code Element     | Convention                     | Example                                                 |
| ---------------- | :----------------------------: | ------------------------------------------------------- |
| Defines          | ALL_CAPS                       | `#define PLATFORM_DESKTOP`                              |
| Macros           | ALL_CAPS                       | `#define MIN(a,b) (((a)<(b))?(a):(b))`                  |
| Variables        | lowerCase                      | `int screenWidth = 0;`                                  |
| Local variables  | lowerCase                      | `Vector2 playerPosition;`                               |
| Global variables | lowerCase                      | `bool fullscreen = false;`                              |
| Constants        | lowerCase                      | `const int maxValue = 8`                                |
| Pointers         | MyType* pointer                | `Texture2D* array;`                                     |
| Float values     | always x.xf                    | `float value = 10.0f`                                   |
| Operators        | value1 * value2                | `int product = value * 6;`                              |
| Operators        | value1 / value2                | `int division = value / 4;`                             |
| Operators        | value1 + value2                | `int sum = value + 10;`                                 |
| Operators        | value1 - value2                | `int res = value - 5;`                                  |
| Enum             | TitleCase                      | `enum TextureFormat`                                    |
| Enum members     | ALL_CAPS                       | `UNCOMPRESSED_R8G8B8`                                   |
| Struct           | TitleCase                      | `struct Texture2D`                                      |
| Struct members   | lowerCase                      | `texture.id`                                            |
| Functions        | TitleCase                      | `InitWindow()`                                          |
| Class            | TitleCase                      | `class Player`                                          |
| Class Fields     | lowerCase                      | `Vector2 position`                                      |
| Class Methods    | TitleCase                      | `GetPosition()`                                         |
| Ternary Operator | (condition)? result1 : result2 | `printf("Value is 0: %s", (value == 0)? "yes" : "no");` |

## Code Preferences
### Aligned Braces
Project uses aligned braces or curly brackets:
```
void SomeFunction()
{
   // TODO: Do something here!
}
```
### Tabs and Trailing Spaces
- Project uses **TABS** instead of 4 spaces.
- Trailing spaces MUST be avoided!
### Conditionals: IF-ELSE > SWITCH
Use switch in these cases:
- Conditions are singular and numerical
- Conditions are NOT boolean and binary
- Cases are multiple and simple to define (at most, 10 lines of code)
### Variables: PUBLIC > PRIVATE
### Loops: FOR > WHILE
Use each of them according to the situation; however, when needed to iterate a certain amount of times, use `for` cases.
### Objects: CLASSES > STRUCTS
Use structs in these cases:
- Variables included are simple
- Object doesn't have functions attached
- Object will be used inside another object (preferably a class)
### Enum Class
- When assigning a value to enum-type variable, it must be specified from which enum class originates
(f.e. currentScene = Scene::TITLE_SCREEN).
### XML Files
If not preset by external programs (such as Tiled), XML Files should have the following guidelines:
- If it refers to a new item/entity, set it as an element.
- If it refers to a characteristic attached to such item/entity, set it as an attribute.
- If such item/entity has some text-based characteristic attached to it (such as information or a name), set it as characters.

# Branch Workflow
The workflow stack to throughout the project is the following:
- All commits will be done on the master branch
- If one person is working on the project, commit using a descriptive title of the code modified
- If more than one person will be working on the project, they must make a copy of the project and work on that copy and, whenever needed, the coder working on the main project should commit an executable build for the others to merge their code with theirs manually.

# Code Reviews
A good code should stick to the following guidelines:
- Follow the naming conventions
- Functions are commented on headers
- Avoid confusing code. If something requires a very convoluted & specific procedure to work, it's a good place to check for optimizations.
- As modular as possible. Avoid the use of specific scalar values for a line of code.

# Performance Budgets
- Resolution: 1280 x 720p (Full HD)
- Framerate: 60 FPS
- Hardware Baseline (Tested):
  - CPU: Intel(R) Core(TM) i5-4460 CPU@ 3.20GHz
  - GPU: NVIDIA GeForce GTX 680
  - Memory: 2 Gb (Minimum: 256 Mb)
- Any of the software and hardware used for this project should be free/cracked (though we never encourage piracy and illegal use of software)

# Data Sharing
All data will be shared in the following platforms:
- GitHub
- Discord

# Version List
| Version        | Requirements/Goal								                                                |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Vertical Slice | Core gameplay of the project. Test whether the core gameplay mechanics are good enough to create a larger game               |
| Alpha          | Fully playable game with all gameplay bits of the game, for it to be accepted as valid version ready to enter the next phase |
| Gold	         | Tested, balanced & fun gameplay, with cleaner visuals and                                                                    |