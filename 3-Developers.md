# Info for developers
## How to clone game's repository
I've recorded a video explaining every step involved in cloning repository and importing into Unity. It may be helpful.

[![Tutorial_about_importing_respository](https://img.youtube.com/vi/ITozyKnQnnw/0.jpg)](https://www.youtube.com/watch?v=ITozyKnQnnw)

## General game's structure

If you clone this project and want to run the game from Unity make sure to run it
from *Disclaimer* scene.

Data persistence across scene is got using a game manager that 
is kept from the very first scene (actually Disclaimer one). That game manager must be unique
so every other level does not have it as it is expected it will be taken from previous scenes.

Testing scenes have their own game managers so they can be run on their own.

## Pull-requests

Feel free to propose any pull request. Just make sure that existing tests pass correctly and 
that any new functionality comes with new tests to cover it.

## Code's licensing

All the codebase is covered with an open source BSD-3 license, so you have plenty of room to 
play with that codebase. 