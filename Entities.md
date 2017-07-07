An entity is an object that is going to move and collide with the world and other objects.
Entities have to be rendered on layer 2. All entities are drawn relative to the player.

## Entity class
This is the base of each entity and each entity has to extend this class.
Each entity has a x, y, width, height. The x and y are the location of the
entity in the world and the width and height are mostly used for drawing purposes.
Those variables are private and have to be returned by getters and setters.
The direction variable is the last direction the entity moved (0 = north, 1 = east, 2 = south, 3 = west);
The direction is also private and uses getters and setters. Entities also have a Rectangle called collider that checks
collision with other entities and tiles*. 
The entity class also has 2 methods. The move and the collision method.
void move(float xa, float ya) : The move method is used to move the entity. It adds the xa and ya variables to
the entities actual x and y. It also sets the directions and checks for collision by calling the Collision() 
method.
boolean collision(float xa, float ya) : Not implemented yet.

## Player class

