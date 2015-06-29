#Object System

####Places

A place is an exclusive location that the player can interact with. When the player is in a place, they can interact with the objects in the place, but cannot interact with objects outside of the place.

Examples:

A room. This is obviously a place. It may contain a table and chair, which are objects. Access to another room might be provided by a door object.

An area of a large room, i.e. the southeast corner of the throne room.

A closet. While not a room in and of itself, it could be represented as a room so that its contents are not available to the player until it is unlocked.


####Objects
All objects have some basic features defined in GameObject. These are a name, and id (generated at creation) a description, and zero or more Actions associated with specific events the object might encounter. Behaviour for most objects will be specified via a subclass. 
E.g. Books, which contain some content, an author and a title in addition to the name and description provided by GameObject.

