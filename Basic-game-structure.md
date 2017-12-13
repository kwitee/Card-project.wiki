# Game type
This is a deck building game. Players build their deck to make it stronger. Every turn they draw number of cards and on the end of the turn they discard them. Game is primarily designed as a multiplayer game, but it could be played also as a single player experience. In this mode the main player drive would be score (how many turn did it take for him to lose). 

# Goal of the game
The goal of the game is to survives the longest. Every player starts with 30 health. When they reach 0, they are eliminated. The last surviving player is the winner. 

# Beggining of the game
All players create basic deck. It's the same for every player. The game randomly decides the first player and he gets the first player token. 

# Game turns
## Turn order
The player with the first player token begins his turn and after him plays the player on his left and so on. Every turn phase is played by every player in order. 

## Turn phases
1. Draw phase: all players draw 5 cards and gain starvation. 
2. Action phase: the player gets one action point and can play action cards from his hand. He can also pay Learning to learn cards (add them to his deck) from [Learning pool](https://github.com/kwitee/Card-project/wiki/Learning%20Pool). The player can end the phase any time. Some actions cost action points. At the end of the phase, all players reset their action points. 
3. Encounter phase: if the player was encountered by another player this turn, he skips the encounter phase. If not, he begins by drawing an encounter card, play encounter cards to win or loose [encounter](https://github.com/kwitee/Card-project/wiki/Encounters). 
4. Second action phase
5. Clean up phase: all players discard their hand and reset learning. All players take starvation damage. First player passes first player token to the left. 
