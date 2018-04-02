# Run Kitty Run 
## Game Overview
In Run Kitty Run, you (the player) are training a cat to be the best mouse catcher. The cat catches the mouse by crossing the finish line at the same time as the mouse (crossing earlier than the mouse does not count as success.) 

The screen shows two tracks, one for the mouse (upper track) and another for the cat (lower track). Both cat & mouse move left to right across the screen toward a finish line along a track with a fixed length (60 meters). On each level, the mouse’s speed is fixed (within a set of possible speeds). 

![Run kitty run screenshot showing the cat and mouse tracks](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/runkittyrun/imgs/rkr-splash.png)

The player controls the cat. On all but the final level, the cat has a delay which means the cat leaves the finish line after the mouse’s head start. As such, the cat must travel faster than the mouse in order to “catch it” at the finish line. The player’s goal is to manipulate the speed of the cat so that it reaches the finish line at the same time as the mouse and “catches it.” 

Depending on the level, the player can control the cat by manipulating either a (a) Speed Control or a (b) Delay Control. 

* The Speed Control is adjusted by clicking the up and down triangles which change speed indicator and numeric value accordingly. Players cannot type a speed in the box which can only be controlled by the arrows. 
* The Delay Control is adjusted by clicking the plus and minus boxes which change the delay indicator. Players cannot type a delay into the box which can only be controlled by the +/- 1 controllers.

Once Player 1 has selected the speed or delay, s/he can lock their decision by clicking ‘Continue.’

![Continue button is highlighted in the run kitty run UI](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/runkittyrun/imgs/player-1-continue.png)

Since multiple students are likely to be sharing a single computer, the additional feature of “betting” was included in the game. After Player 1 adjusts settings to catch the mouse, but before the race is run, the Player 2 can make a prediction of whether the cat will catch the mouse (tie), or reach the finish line early (before the mouse) or late (after the mouse). The purpose of betting is to (a) engage other students who are not directed controlling the cat, and (b) encourage conversation between students. Correct bets earn Player 2 +1 additional points. Incorrect bets have no effect on Player 2’s score.

![Player 2 betting buttons appear after player 1 sets a speed or delay](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/runkittyrun/imgs/player-2-bet.png)

If a cat catches a mouse, Player 1 earns +1 star (indicated in the score box in the upper right corner of the screen.) When Player 1 gets 3 stars, the game advances to the next level.

The ultimate learning goal is for players to manipulate these controls and then develop an intuition between the graphs/representations and seeing the animations linked to these graphs. 

## Level Overview
There is a brief tutorial/introduction to the game, which automatically plays at the launch of the game. It can be accessed at any time by clicking “Tutorial” from the Level Selection Menu.

There are seven levels of the game, as follows:

![Run Kitty Run Levels](https://www.dropbox.com/s/vtqgzlkbli7gl1r/RunKittyRun_levels.png?raw=1)

Each level’s problems are drawn from a data table of values (mouse speed, cat delay, and cat speed) which taken together produce round numbers which are easy to do mental mathematics. Since the goal of the game is to promote observation, intuitive linkages between graphs and motion, and discussion among students (rather than simply reinforcing calculations), these numbers were chosen to make the calculations relatively easy and the intuition more apparent.  

## Feedback
Once the race is run, the players get feedback on what happened. 
* The players see visually when the cat and mouse reached the finish, and whether or not the play successfully adjusted the cat to tie.
* The success of the cat determines whether the player continues to the next question/level.
* Player 1 also receives verbal feedback across the bottom of the screen, indicating whether the cat was early / on time / late.
* Player 2 also receives verbal feedback across the bottom of the screen, indicating whether their bet was correct.  
* The Bet does not have any impact on whether the player advances to the next question/level. 

![Both users receive feedback after the race is done](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/runkittyrun/imgs/race-done.png)


## Win State
Problems are arranged across seven the levels. 

The player must get the problem correct on the first try in order to get a star. The player then gets another problem of the same type (in the same level). Once a player gets three stars in a given level (three correct answers on the first try), s/he advances to the next level.

Once the player has completed all levels, the game is over.

## Logging
Detailed information about logging can be found on [the logging wiki page](https://github.com/CLIxIndia-Dev/runkittyrun/wiki/Run-Kitty-Run-Logging).

