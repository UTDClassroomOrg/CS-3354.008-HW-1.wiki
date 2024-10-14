# HW 1 ‐ Part A: Formulating Software Requirements 

## List of Formulated Functional Requirements:

<!DOCTYPE html>
FR | Description | Priority (1-2): Ranking by dependencies
-- | -- | --
FR1 | Tank Fight game must allow the player to select a WASD key on the keyboard in order to move in all 4 directions on the main map. | 1
FR2 | Tank Fight game must allow the player to move throughout the duration of the entire round. | 2
FR3 | Tank Fight game must allow the player to update their new high score into the global leaderboard. | 4
FR4 | Tank Fight game must allow the player to save their high score into the global leaderboard. | 3

**Note:** The reason for prioritizing these requirements is because one depends on the other to work and they are both built alongside each other.


## List of Formulated Non-functional (Quality) Requirements:

<!DOCTYPE html><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: var(--base-size-16); caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">(Non-functional requirements are aspects of a system that do not involve specific features or functions. Instead, they focus on the system's appearance and user experience, which cannot be measured or implemented independently. These requirements need to be transformed into a specific feature, operation, or functionality in order to be achieved.)</p>
NFR | Description | (Clarification) What does it mean? | (Operationalization) Map to FR - Traceability between NFRs and FRs
-- | -- | -- | --
NFR1 | Tank Fight game must have a user-friendly interface to ensure ease of gameplay. | Features that make the game user-friendly: providing an on-screen real-time movement icon, displaying collected powerups and how long they would last, displaying the time duration of the round, etc. | FR1
NFR2 | Tank Fight game must have a scoring system. | Scores are calculated by: duration of the round (how long it took to win) + pass/fail system depending on whether you defeated the enemy/AI tank or not. If defeated successfully, you get a pass + the round ends. Else, you get a fail and the round ends. Both will yield a new score for the leaderboard | FR3, FR4


### Constraints:

(Constraints typically refer to limitations imposed by the system's environment, hardware, or other external factors that may impact the design and implementation of the system. They are not FRs and NFRs.)

C1. Tank Fight game must have every group member working on an aspect of it, whether it is the Greenfoot coding or the UML diagramming or the features/systems designing.

C2. Tank Fight game must have features that make it unique such as powerups and a logins system, setting it apart from other already existing single-player 2D tank games.

C3. Tank Fight game must have a login system as it is a project requirement to do so.