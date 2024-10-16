## Brainstorming and Classification Result:

Here is the brainstorming classification of the requirements into different categories:

### Nouns:
* Tank Fight game
* Player
* Tank
* Main Map
* Ammo
* Bullet
* Turret
* WASD key movement
* Win
* Time Ran Out or Draw
* Lose
* Score
* Highscore
* Powerup
* Ammo Pack
* Tutorial/Instructions
* Arrow Keys icon
* Enemy/AI/Computer
* Round
* Time/Duration
* Gameplay experience

### Adjectives:
* W = Forward
* A = Left
* D = Right
* S = Backward
* 2+ keys = Diagonal/Multidirectional
* Complicated
* Developed

### Verb/Noun Phrases:
* Select between WASD keys to move
* Select between arrow keys to turn the tank turret
* Click with mouse to fire a bullet
* Destroy the enemy tank to win the round
* Be destroyed by the enemy tank to lose the round
* Destroy the enemy tank in the time duration of the round
* Interact with the main map, features such as obstacles and powerups
* Reload ammo by collecting ammo pack when it spawns on the main map
* Gain initial score by ending the round, whether you win or lose
* Gain high score by beating your previous highest score
* Add score to leaderboard if you are logged in as a verified user
* Play anonymously if you are logged in as a guest
* View leaderboard to see your and others' high scores
* Play the tutorial from the main menu
* Provide simple yet time-passing immersed gameplay

### Aggregation/Composition Phrases:
* Scores
* Round durations


## Classification:

Here is the actual classification of the requirements into different categories:

### Data-Fields:
* Scores
* Round outcomes (win/lose)

### Classes:
* Tank Fight game
* Player
* Tank
* Main Map
* Enemy Tank
* Interactables (Powerups, Ammo Refill Pack, Obstacles)

### Aggregation/Composition:
* Scores (data-field)
* Round durations (association)

### Verbs:
* Select
* Move forward/backward/left/right/multidirectional
* Win round
* Lose round
* Run out of time
* Pick up powerup
* Pick up ammo pack
* Reload ammo/bullets
* Provide tutorial
* Provide login feature
* Save score if logged in
* Play as guest to be anonymous
* Display arrow keys icon onscreen for turret rotation
* Click on left mouse key to fire a bullet
* Determine if ammo has run out in the tank
* Determine if the round has ended (time ran out/player win or lose outcome)

### Noun Phrases:
* Scores
* Round durations

### Association:
* Player selects a key to move tank
* Player clicks desired key or holds it down to move
* Player moves the tank in intended direction for n distance
* Player destroys enemy tank and wins the round before time runs out
> Tank Fight game allows the player to view the results (time taken, # of powerups gathered, win/lose outcome)

> Tank Fight game allows the player to save their score if it is: higher than the current high score and they are logged in

> Tank Fight game allows the player to start a new round or exit to the main menu
* Player is destroyed by enemy tank and loses the round before time runs out
> Tank Fight game allows the player to view the results (same as above)

> Tank Fight game allows the player to save their score (if it meets the same requirements as above)

> Tank Fight game allows the player to start a new round or exit to the main menu
* Player runs out of the time and round ends
> Tank Fight game allows the player to view the results (barring the win/lose outcome)

> Tank Fight game does not provide a score due to round duration being fully elapsed

> Tank Fight game allows the player to start a new round or exit to the main menu

## Tank Fight game Domain Model
<img width="880" alt="Screenshot 2024-10-15 at 6 40 38 PM" src="https://github.com/user-attachments/assets/e69e0c3d-57c7-46bf-bedf-e9d95f923350">