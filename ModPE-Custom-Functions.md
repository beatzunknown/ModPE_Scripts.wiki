## Player
### Player.addHealth
```javascript
function Player.addHealth(amount){
    Entity.setHealth(getPlayerEnt(), Entity.getHealth(getPlayerEnt()) + amount);
}
```
* This function adds the specified health to the player's current health.
* The parameter `amount` accepts an integer.

Example: `Player.addHealth(5);`
### Player.removeHealth
```javascript
function Player.removeHealth(amount){
    Entity.setHealth(getPlayerEnt(), Entity.getHealth(getPlayerEnt()) - amount);
}
```
* This function acts like `Player.addHealth`, but it removes the specified health from the player instead of adding it
* The parameter `amount` accepts an integer.

Example: `Player.removeHealth(5);`
### Player.getHealth
```javascript
function Player.getHealth(){
    return Entity.getHealth(getPlayerEnt());
}
```
* This function is a variant of `Entity.getHealth(getPlayerEnt());`
* This function can be used to quickly alter the player's health.

Example: `Player.setHealth(Player.getHealth() - 1);`