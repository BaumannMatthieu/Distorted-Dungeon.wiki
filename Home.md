Welcome to the Distorted-Dungeon wiki!

DD uses an entity component system which contains the following components :
- Movable : associated with entitys that can move (rotation and translation in the world). Variables that we can find are :
      * the direction vector
      * velocity 
      * position vector
      * quaternion which tells us about the orientation of the entity

- Renderable is associated to a generic Renderable object. The renderable object is currently defined for cubes, lines, planes, .obj mesh, billboards
- Collisable is a generic component which is associated with a type. The type can be either an AABB 3d or a 2d AABB, Non Axe Oriented Box collisions could be implemented further.
- Carryable denotes entitys which can be carried by other entitys i.e. all objects that one can put in his inventory or can equip. This includes the following attributes :
      * the weight
      * its price
      * the name
      * a description of the entity
      * more specialized attributes like the damage rate, the speed of attack
- Effect refers to entity that can produce an effect. It contains a std::function which can be called e.g when a player interact or for enter in collision with it, we can call the effect.
- Motion tells us entitys that are following different motion pattern i.e. continuous rotation, a displacement between two point A and B, etc...