***
`public void setCornerX( double input )`
- Sets the _x-position_ of the top left corner of the Entity
- An input of _0_ would align the Entity's left side with the Frame's left side
- An input of __GameMaster.getWidth() - getRect().getWidth()__ would align the Entity's right side with the Frame's right side
- Equivalent to __setCenterX( input + getWidth() )__

***
`public void setCornerY( double input )`
- Sets the _y-position_ of the top left corner of the Entity
- An input of _0_ would align the Entity's top side with the Frame's top side
- An input of __GameMaster.getHeight() - getRect().getHeight()__ would align the Entity's bottom side with the Frame's bottom side
- Equivalent to __setCenterY( input + getHeight() )__

***
`public void setCornerPosition( double inputx, double inputy )`
- Performs __setCornerX( inputx )__
- Performs __setCornerY( inputy )__

***
`public void setCenterXPosition( double input )`
- Sets the _x-position_ of the center-point of the Entity

***
`public void setCenterYPosition( double input )`
- Sets the _y-position_ of the center-point of the Entity

***
`public void setCenterPosition( double inputx, double inputy)`
- Performs __setCenterXPosition( inputx )__
- Performs __setCenterYPosition( inputy )__
***
`public void offsetXPositionBy( double input )`
- Moves the Entity _input_ units in the x direction

***
`public void offsetYPositionBy( double input )`
- Moves the Entity _input_ units in the y direction

***
`public void offsetPositionBy( double inputx, double inputy )`
- Performs __offsetXPositionBy( inputx )__
- Performs __offsetYPositionBy( inputy )__

***
`public void setXVelocity( double input )`
- Sets the _x-velocity_ of this Entity
- Speed will remain constant unless _friction_ is not 0.0; see __setFriction( double input )__
- Speed will be set at _max-x-speed_ if _input_ is greater than _max-x-speed_; see __setMaxXSpeed( double input )__

***
`public void setYVelocity( double input )`
- Sets the __y-velocity__ of this Entity
- Speed will remain constant unless _friction_ is not 0.0; see __setFriction( double input )__
- Speed will be set at _max-y-speed_ if _input_ is greater than _max-y-speed_; see __setMaxYSpeed( double input )__

***
`public void setVelocity( double inputx, double inputy )`
- Performs __setXVelocity( inputx )__
- Performs __setYVelocity( inputy )__

***
`public void offsetXVelocityBy( double input )`
- Increases or decreases the Entity's _x-velocity_ by _input_
- Equivalent of __setXVelocity( getXVelocity() + input )__

***
`public void offsetYVelocityBy( double input )`
- Increases or decreases the Entity's _y-velocity_ by _input_
- Equivalent of __setYVelocity( getYVelocity() + input )__

***
`public void offsetVelocityBy( double inputx, double inputy )`
- Performs __offsetXVelocityBy( inputx )__
- Performs __offsetYVelocityBy( inputy )__

***
`public void setXAcceleration( double input )`
- Sets the Entity's _x-acceleration_ to _input_
- Entity's _x-velocity_ will increase/decrease by _input_ every game tick
- Entity will not change speed once _x-velocity_ has reached _max-x-speed_
- Equivalent of __offsetXVelocityBy( input )__ every tick

***
`public void setYAcceleration( double input )`
- Sets the Entity's _y-acceleration_ to _input_
- Entity's _y-velocity_ will increase/decrease by _input_ every game tick
- Entity will not change speed once _y-velocity_ has reached _max-y-speed_
- Equivalent of __offsetYVelocityBy( input )__ every tick

***
`public void setAcceleration( double inputx, double inputy )`
- Performs __setXAcceleration( inputx )__
- Performs __setYAcceleration( inputy )__

***
`public void offsetXAccelerationBy( double input )`
- Increases/decreases the Entity's _x-acceleration_ by _input_

***
`public void offsetYAccelrationBy( double input )`
- Increases/decreases the Entity's _y-acceleration_ by _input_

***
`public void offsetAccelerationBy( double inputx, double inputy )`
- Performs __offsetXAccelerationBy( inputx )__
- Performs __offsetYAccelerationBy( inputy )__

***
`public void setFriction( double input )`
- Sets the Entity's _friction_ to _input_
- The Entity will continuously slow down by _friction_ in both directions until it reaches 0
- Equivalent of __offsetVelocityBy( input, input )__ every tick
- Entity will require constant _acceleration_ equal to _friction_ to maintain speed
- Entity will require constant _acceleration_ greater than _friction_ to gain speed
- Entity will not move if _acceleration_ is less than _friction_

***
`public void setWidth( double input )`
- Sets the Entity's _width_ to _input_
- Entity's center-point remains unchanged (Entity resizes with center staying in place)

***
`public void setHeight( double input )`
- Sets the Entity's _height_ to _input_
- Entity's center-point remains unchanged (Entity resizes with center staying in place)

***
`public void setSize( double inputx, double inputy )`
- Performs __setWidth( inputx )__
- Performs __setHeight( inputy )__
- Entity's center-point remains unchanged (Entity resizes with center staying in place)