`public void setCornerPosition( double inputx, double inputy )`
- Sets the position of the top left corner of the Entity

***
`public void setCornerX( double input )`
- Sets the x position of the top left corner of the Entity
- An input of 0 would align the Entity's left side with the Frame's left side
- An input of GameMaster.getWidth() - getRect().getWidth() would align the Entity's right side with the Frame's right side

***
`public void setCornerY( double input )`
- Sets the y position of the top left corner of the Entity
- An input of 0 would align the Entity's top side with the Frame's top side
- An input of GameMaster.getHeight() - getRect().getHeight() would align the Entity's bottom side with the Frame's bottom side

***
`public void offsetXPositionBy( double input )`
- Moves the Entity __input__ units up/down