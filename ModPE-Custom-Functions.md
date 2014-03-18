## Player
### Player.addHealth
```javascript
function Player.addHealth(amount){
    Player.setHealth(Entity.getHealth(getPlayerEnt()) + amount);
}
```
Example: `Player.addHealth(5);`