Position Modes allow Tags and Albums to be positioned in certain ways.

`PositionMode.BY_RECT` causes Tags and Albums to follow the coordinates of the Entity they are attached to.

`PositionMode.BY_INPUT` allows the dev to input the x and y coordinates of the rect through: 

`setCornerX(int input)` sets the x-coordinate of the top left corner of the Attachable

`setCornerY(int input)` sets the y-coordinate of the top left corner of the Attachable

`setCornerPosition(int inputx, int inputy)` sets the coordinates of the top left corner of the Attachable

`setCenterX(int input)` sets the x-coordinate of the center of the Attachable

`setCenterY(int input)` sets the y-coordinate of the center of the Attachable

`setCenterPosition(int inputx, int inputy)` sets the coordinates of the center of the Attachable

If you wish to use lambda expressions to move the Tags and Albums in input mode, see lambdas
