Welcome to the HeptaG wiki!

HeptaG (7G) is 7 in 1 Game it covers all basic DOS based games like Bricks , Cannon Ball, Nibble etc.

![](https://cloud.githubusercontent.com/assets/13704236/9560623/ea29fb34-4e3b-11e5-97ed-bd94cb101c89.jpg)

## 1.BRICKS

The popular Brick breaking or ARKANOID game in which the player moves a paddle to strike a ball against a brick wall thereby breaking it
Totally there are 50 bricks.

![](https://cloud.githubusercontent.com/assets/13704236/9560639/a9e53f06-4e3c-11e5-95bf-2bfcd3322fa2.jpg)

## 2.CANNON BALL

In this game the player is to strike a tower located at a random distance.The player has to specify the velocity and the angle wrt horizontal the cannon is to be fired .The cannon takes a parabolic path.There are 5 levels & the height of the tower decreases in every level wheras the no. of towers to be hit and points obtained increase.
If a cannon doesnt hit a tower u lose a life (max 3 per level).

![](https://cloud.githubusercontent.com/assets/13704236/9560641/c8197a32-4e3c-11e5-8028-9067733bc0c5.jpg)

## 3.ALPHA BETA

This is an extension of the word game cows & bulls.
The computer thinks of a word which is to be guessed by the player it may be a 4 ,5 ,6 letter word.
The player gives words to the computer based on which the computer gives the values of A & B.The player also needs to specify the entry ie left or right.
A is the number of letters in the correct position and B is the no. of letters in the wrong position.
eg.
Computer thinks of the word QUICK

player gives the word             FLICK
here I , C,K  are in correct position hence A=3 B=0
player gives the word             USHER
here U is present in the word but at wrong position hence  A=0 B=1
Now let us see an eg in which the no. of letters are not the same
user  gives the word                GIVE
and specifies LEFT entry
here the computer compares QUIC  with GIVE ie, 1st 4 letters and gives result
A=0,B=1
user gives word QUIT and specifies RIGHT entry
the computer compares UICK with QUIT ie last 4 letters and gives the result
A=0 B=2

![](https://cloud.githubusercontent.com/assets/13704236/9560638/9b0e8dfc-4e3c-11e5-82d7-e14e39f72230.jpg)

## 4.NIBBLE

This is a popular game also known as snake or worm(blue object)  in which the player moves the worm around in order to obtain food ( red object)  while doing so the worm should not collide with itself or the boundary which results in loss of life . There are 3 lives per level and 5 levels in all & at each higher level the worm moves faster.

![](https://cloud.githubusercontent.com/assets/13704236/9560644/f7d32836-4e3c-11e5-8501-1f1d6678e30f.jpg)

## 5.BATTLE SHIP

In this game the computer sets a battlefield with some destructive weapons at strategic positions which the player has to find and destroy .The player gets 4 chances every cycle and the computer tells the player which of its weapons are destroyed.
The computer has 
5 Aircrafts arranged as 1 central and 1 each at every diagonal position
4 Battlers arranged in a vertical line
3 Cruisers arranged in a horizontal line
2 Destroyers arranged in a diagonal
1 Submarine 
The player clicks on a blank position and after 4 such chances the computer gives the weapons that have been destroyed 
eg. abxc	if 1 A 1B & 1C have been destroyed.
The player is to give the next set of positions based on the relative positions of the weapons.

![](https://cloud.githubusercontent.com/assets/13704236/9560640/b7b52be6-4e3c-11e5-937e-da15b4643464.jpg)

## 6.GOBBLE
In this the player 'H' who wears blue color is meant to collect diamonds 'D' (yellow) without colliding with his enemies 'M' (red)who track him down .Collision results in loss of life  of both the enemy and the player .The player can reappear on the other side of the arena .A slow starter also loses out because he is 'gobbled' by his enemies.

![](https://cloud.githubusercontent.com/assets/13704236/9560643/ea740a66-4e3c-11e5-8f6a-825db71eda21.jpg)

## 7.HUNTER
In the game the player(BROWN) moves a gun around with the aim of shooting the target(RED) which also shoots back .Both adversaries have an initial health of 100 each stationary shootin doesnt help as the target will overpower the stationary player and the player has 150 bullets to shoot.

![](https://cloud.githubusercontent.com/assets/13704236/9560642/d7dfbfe4-4e3c-11e5-8cc2-70e16e69b2df.jpg)



Game developed by
A.C.VIVEK
Completed on 3/08/2005
Compiled in Turbo C++ on Windows Platform
Graphics header file path c:/tc/  
words.txt is the file used by the game Alpha Beta to pick random words.

Notes
In order to change it alter the prg which contains initgraph(...) in the main() function and replace the 3rd argument by the location of the graphics.h header file.Compile & execute in Turbo C++.