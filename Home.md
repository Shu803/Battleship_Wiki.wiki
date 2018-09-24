# Synopsis:  
## 1. Team and Title Details
### Game Title
- Battleship
### Team Members
- Ng Chin Shu
- Ng Yi
- Bong Jin Hong


## 2. Overview of the gameplay
Battleship is a multiplayer guessing game. It is played on a board which represents the sea. In the beginning, both players will strategically arrange their ships’ position throughout the board. The placement of the ships is hidden to the opponent. After completing this step, with one player per turn manner, player tries to hit the concealed ships by selecting the tile on the opponent’s board. If any of the ships are hit, the player can have a consecutive chance to hit again. This step repeats until he/she misses the shot. When all of the ships of one player are shot. The game ends.

The target platform that our team targeted is Windows. In term of visual style, the game interface should be clean and simple to avoid confusion of players. On the other hand, the team decides to use the sounds that are cartoonish and happy to differentiate our game from others.


## 3. Game screens and flow
- intro/splash screen (click to start)<br/>
![splash screen](https://user-images.githubusercontent.com/18653633/45966313-5841d100-c05d-11e8-81ce-5afe14f4e1f1.PNG)
- main menu (click to play/click options to options screen)<br/>
![main menu screen](https://user-images.githubusercontent.com/18653633/45966314-5841d100-c05d-11e8-8a68-7128af731670.jpg)
- sound settings (allow users to adjust volume)<br/>
- Selecting difficulties screen<br/>
![selecting difficulties screen](https://user-images.githubusercontent.com/18653633/45966316-58da6780-c05d-11e8-92e3-1cdcbd125228.PNG)
- How to play?<br/>
![how to play](https://user-images.githubusercontent.com/18653633/45966307-537d1d00-c05d-11e8-849e-86652fea71e2.PNG)
- Placing Ship screen<br/>
![placing ship screen](https://user-images.githubusercontent.com/18653633/45966315-58da6780-c05d-11e8-9d03-dda61b40dc44.PNG)
![sound settings screen](https://user-images.githubusercontent.com/18653633/45966318-58da6780-c05d-11e8-8b4f-42bb87d9c42d.PNG)
- in-game (gameplay)<br/>
![gameplay screen](https://user-images.githubusercontent.com/18653633/45966303-51b35980-c05d-11e8-9e10-88761fde0f6b.PNG)
- high-score (show results after gameplay)<br/>
![hall of famr](https://user-images.githubusercontent.com/18653633/45966304-52e48680-c05d-11e8-9c93-ab73390a2e1f.PNG)
- closing-credits (show team info)<br/>
![credit screen](https://user-images.githubusercontent.com/18653633/45966299-50822c80-c05d-11e8-91ee-7fd7d3e029e0.PNG)
### Game Screen Flow Chart

![game screen flow chart](https://user-images.githubusercontent.com/18653633/45923737-c634ae00-bf20-11e8-9425-cd5057fb2b15.png)

## 4. User Interface
- ### Splash Screen
After starting the program, the player will be directed to splash screen. In this screen, the player will be prompted to click any button to enter into the main menu.
- ### Main Menu Screen
In this screen, there’s few options that the player can choose, which are “Play Game”, “Hall of Fame”, “How to Play?”, “Sound setting”, “Credit”.
<br/>
<br/>
When user choose:
- a) Play Game -> direct the player to the choose difficulty screen
- b) Hall of Fame -> direct the player to Hall of Fame screen
- c) How to Play? -> direct the player to How to Play? Screen
- d) Sound Setting -> direct player to sound screen
- e) Credit -> direct player to credit screen
- ### Choose Difficulty Screen
In this screen, three difficulties modes will be presented to player to enable them to choose either one of them. The difficulties modes are easy, medium and hard. The difficulties will determine the level of the AI that the player against within the upcoming game round.
<br/>
<br/>
After the player finish choosing the difficulty screen, they will be go to the Setting Up the Ship screen.
- ### Setting Up the Ship
In this screen, the player will need to place five ships on the game board. After finish placing the ships, they will be direct to the Gameplay screen. 
- ### Gameplay Screen
This is where the gameplay occurs. In this screen, two board will be placed on the screen. One of the board is for the computer AI, while another board is the player’s. The ships on the AI board will be invisible for player as player will need to guess where the AI ships location are placed. 
<br/>
<br/>
This is a one turn-based game. Therefore, player and AI will be given one turn each round to guess the location of the ship of each other. However, if anyone guess the opponent ship location, then the hitter will be given another turn to guess.
<br/>
<br/>
When the game end, either by player winning or losing, player will be direct to Score Display screen.
If player choose to quit the game, then player will be direct to Main Menu. 
- ### Score Display Screen
This screen will show the player score in the game that has just ended.
<br/>
<br/>
Player has the options to continue to Hall of Fame screen or Main Menu.
- ### Hall of Fame (Ranking Screen)
This screen contains all the score that has been achieved by player in previous games.
- ### How to Play? Screen
This screen contains the tutorial on how to play this battleship game.
- ### Sound (settings) Screen
This screen allows the player to adjust the sound volume of the game.
- ### Credit Screen
This screen will display the creators and contributors in the making of this battleship game.

## 5. Gameplay
### How to play?
- This battleship game is played by a player and an AI who places their battleships on their own 10x10 board. Moves will be declared when the player click on a tile and try to bombard AI’s battleship. If player successfully destroyed the AI’s battleship before AI’s destroy the players battleship, Player win, else player lose.

### Legal Moves
- All the ship must be deployed on the board and not intersect with each other
- A tile can only be chose once.
- Moves have to be chose inside the 10x10 board.
- If the player successfully hit opponent battleship, the player’s turn remain until it miss.
- The game shall end if one player successfully destroyed all the deployed battleship of its opponent.

### Images
- Image of 5 types of ships (refer to: http://www.battleshiponline.org/how-to-play-battleship.php)
- Background Image
- Board Image
- Win Image
- Lose Image
### Sounds
- Play sinking sound effect when player fails to hit the ship.
- Play explosive sound effect when player successfully hit the ship.


## 6. Assets
- 5 types of ships with different length
- game boards
- score board
- background image
- explosive sound (when hit the shot)
- sink sound (when miss the shot)
- background audio
- victory sound (audio for winner)
- defeat sound (audio for loser)


1. Team and Title Details
**Note who is in your team and the title of the game.**

2. Overview of the gameplay.
**A very short description of the story (a few sentences), target platform, visual style
and audio style.**

3. Game screens and flow.
**Show the basic screens of the game and how a player can get between each. (See
the Notes at the end of this document.) For example, show the intro/splash screen,
main menu, options, in-game, high-score, closing credits, etc.**

4. User Interface
**For any of the screens you have noted, describe the details. Be particular about the
in-game interaction the player does. Note visual changes and sounds that would be
played.**

5. Gameplay
**Describe the mechanics or rules of the game. For example, what is the result of a
player move, what is a legal move, and so on. Think about what events occur
during game play, and what would be needed (such as rules, images or sounds).**

6. Assets:
**List what assets are needed. This includes images and sounds. There is no need
for actual images, just a clear list of what is needed.**