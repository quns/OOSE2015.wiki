# The Following is a breakdown of all currently planned classes the are to be implemented, along with the components of each class in loose format.
##  MainLoop
The "Main" class wherein the while loop which runs code every frame, is located. This would count as the "main" or "update" loop in most other applications.  
The player is located within this class instead of his own as the player is static.  

**Variables:** paddleX(int), paddleY(int), paddleW(int), paddleH(int),PowerModifiers(int), health(int), balls(object), blocks(object)  

**Functions:** CreateLevel, ReadKeys

## Ball
The ball which bounces around the screen. All of the collisions are calculated from within this class, except for the PowerUp collisions.  

**Variables:** xPos(int), yPos(int), collision(boolean), alive(int), diameter(int)  

**Functions:** CheckPosition

## Block
The blocks that make up the obstacles that the player needs to destroy to win the level.  

**Variables:** xPos(int), yPos(int), health(int), width(int), height(int)  

**Functions:** SpawnPowerUp

## PowerUp
The power ups that can spawn randomly when breaking blocks, granting the player certain effects.  

**Variables:** xPos(int), yPos(int), PowerNumber(int)  

**Functions:** 