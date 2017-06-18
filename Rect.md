***
`public void setCornerX( double input )`
- Sets the __x-position__ of the top left corner of the Entity
- An input of __0__ would align the Entity's left side with the Frame's left side
- An input of __GameMaster.getWidth() - getRect().getWidth()__ would align the Entity's right side with the Frame's right side
- Equivalent to __setCenterX( input + getWidth() )__

***
`public void setCornerY( double input )`
- Sets the __y-position__ of the top left corner of the Entity
- An input of __0__ would align the Entity's top side with the Frame's top side
- An input of __GameMaster.getHeight() - getRect().getHeight()__ would align the Entity's bottom side with the Frame's bottom side
- Equivalent to __setCenterY( input + getHeight() )__

***
`public void setCornerPosition( double inputx, double inputy )`
- Performs __setCornerX( inputx )__
- Performs __setCornerY( inputy )__

***
`public void setCenterXPosition( double input )`
- Sets the __x-position__ of the center-point of the Entity

***
`public void setCenterYPosition( double input )`
- Sets the __y-position__ of the center-point of the Entity

***
`public void setCenterPosition( double inputx, double inputy)`
- Performs __setCenterXPosition( inputx )__
- Performs __setCenterYPosition( inputy )__
***
`public void offsetXPositionBy( double input )`
- Moves the Entity __input__ units in the x direction

***
`public void offsetYPositionBy( double input )`
- Moves the Entity __input__ units in the y direction

***
`public void offsetPositionBy( double inputx, double inputy )`
- Performs __offsetXPositionBy( inputx )__
- Performs __offsetYPositionBy( inputy )__

***
`public void setXVelocity( double input )`
- Sets the __x-velocity__ of this Entity
- Speed will remain constant unless __friction__ is not 0.0; see __setFriction( double input )__
- Speed will be set at __max-x-speed__ input is greater than __max-x-speed__; see __setMaxXSpeed( double input )__

***
`public void setYVelocity( double input )`
- Sets the __y-velocity__ of this Entity
- Speed will remain constant unless __friction__ is not 0.0; see __setFriction( double input )__
- Speed will be set at __max-y-speed__ input is greater than __max-y-speed__; see __setMaxYSpeed( double input )__

***
`public void setVelocity( double inputx, double inputy )`
- Performs __setXVelocity( inputx )__
- Performs __setYVelocity( inputy )__

***
`public void offsetXVelocityBy( double input )`
- Increases or decreases the Entity's __x-velocity__ by __input__
- Equivalent of __setXVelocity( getXVelocity() + input )__

***
`public void offsetYVelocityBy( double input )`
- Increases or decreases the Entity's __y-velocity__ by __input__
- Equivalent of __setYVelocity( getYVelocity() + input )__

***
`public void offsetVelocityBy( double inputx, double inputy )`
- Performs __offsetXVelocityBy( inputx )__
- Performs __offsetYVelocityBy( inputy )__

***
`public void setXAcceleration( double input )`
- Sets the Entity's __x-acceleration__ to __input__
- Entity's __x-velocity__ will increase/decrease by __input__ every game tick
- Entity will not change once __x-velocity__ has reached __max-x-speed__
- Equivalent of __offsetXVelocityBy( input )__ every tick

***
`public void setYAcceleration( double input )`
- Sets the Entity's __y-acceleration__ to __input__
- Entity's __y-velocity__ will increase/decrease by __input__ every game tick
- Entity will not change once __y-velocity__ has reached __max-y-speed__
- Equivalent of __offsetYVelocityBy( input )__ every tick

***
`public void setAcceleration( double inputx, double inputy )`
- Performs __setXAcceleration( inputx )__
- Performs __setYAcceleration( inputy )__

***
`public void offsetXAccelerationBy( double input )`
- Increases/decreases the Entity's __x-acceleration__ by __input__

***
`public void offsetYAccelrationBy( double input )`
- Increases/decreases the Entity's __y-acceleration__ by __input__

***
`public void offsetAccelerationBy( double inputx, double inputy )`
- Performs __offsetXAccelerationBy( inputx )__
- Performs __offsetYAccelerationBy( inputy )__

***
`public void setFriction( double input )`
- Sets the Entity's __friction__ to __input__
- The Entity will continuously slow down by __friction__ in both directions until it reaches 0
- Equivalent of __offsetVelocityBy( input, input )__ every tick
- Entity will require constant __acceleration__ equal to __friction__ to maintain speed
- Entity will require constant __acceleration__ greater than __friction__ to gain speed
- Entity will not move if __acceleration__ is less than __friction__

***
`public void setWidth( double input )`
- Sets the Entity's __width__ to __input__
- Entity's center-point remains unchanged (Entity resizes with center staying in place)

***
`public void setHeight( double input )`
- Sets the Entity's __height__ to __input__
- Entity's center-point remains unchanged (Entity resizes with center staying in place)

***
`public void setSize( double inputx, double inputy )`
- Performs __setWidth( inputx )__
- Performs __setHeight( inputy )__
- Entity's center-point remains unchanged (Entity resizes with center staying in place)