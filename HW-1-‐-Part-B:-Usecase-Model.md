**_"Usecase"_** is a business process that starts with an actor, ends with an actor, and the actor will accomplish some goals.

_**"Usecase Model"**_ is essentially a collection or set of all these interactions between the system and the actors. It consists of:

_**"Abstract Usecase"**_ is a concise or brief name for a usecase.

_**"High-level Usecase"**_ is the scope of the use case, indicating when it begins and when it ends.

_**"Usecase text (Expanded)"**_ is a specific example of a particular interaction between an actor and the system. It provides a detailed description or scenario of how the actor and system will interact.

_**"Usecase diagram"**_ is a visual representation of user-system interactions.


## Abstract and Highlevel Usecases
<!DOCTYPE html>

| UC1. Player can move the tank in the main map (abstract usecase) |
| ------------- |
| TUCBW: The Tank Fight round starts and the player's tank is placed into the main map. The tank can be moved with WASD keys. |
| TUCEW: The Tank Fight round ends and the player is sent back to the menu screen user interface, thereby leaving the main map. |

| UC2. Player can click with the mouse to fire a bullet (abstract usecase) |
| ------------- |
| TUCBW: The player's tank can fire one bullet per mouse click, in any free direction within the bounds of the main map. |
| TUCEW: The player's tank runs out of bullets/ammo and cannot fire any more bullets unless an ammo pack is collected. |


## Usecase text (Expanded) using the two-column format
<!DOCTYPE html>

| UC2. Player can click with the mouse to fire a bullet |
| ------------- |
| Precondition: Player should rotate the tank turret using arrow keys functionality to the desired direction. |

| Actor: Player/Tank | System: Tank Fight game |
| ------------- | ------------- |
| TUCBW: The player's tank can fire one bullet per mouse click, in any free direction within the bounds of the main map. | 2. Tank Fight game checks if the player's tank has ammo left to fire a bullet. <br> 2a. If the player's tank has ammo left, a mouse click with fire one bullet successfully. <br> 2b. If the player’s tank does not have ammo left, a mouse click will not do anything. <br> 2a. i) If a bullet is fired successfully, the player’s tank ammo count is reduced by x-1. <br> 2a. ii) If no bullet is fired, the player’s tank ammo count remains the same. |
| 3. In the case of 2b from the previous cell, the player’s tank ammo has to be reloaded in order to fire bullets. <br> 3a. If an ammo pack is present in the main map, it can be picked up by the player’s tank to reload the ammo count. <br> 3b. If no ammo pack is present in the main map, the player has to wait for one to spawn or collect a powerup to use another type of ammo. | TUCEW: The player's tank runs out of bullets/ammo and cannot fire any more bullets unless an ammo pack is collected. |

| Postcondition: Player should search for an ammo pack since they are out of bullets. |
| - |


## Usecase Diagram
<img width="577" alt="Screenshot 2024-10-15 at 12 17 38 PM" src="https://github.com/user-attachments/assets/b1833364-c69f-48fe-8285-7dbe000756b7">