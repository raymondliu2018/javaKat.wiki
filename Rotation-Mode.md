Rotation Modes allow images to be rotated in different ways

`RotationMode.BY_VELOCITY` Takes the velocity of the Entity attached to rotate the image.

`RotationMode.BY_ACCELERATION` Takes the acceleration of the Entity attached to rotate the image.

`RotationMode.BY_INPUT` Allows the dev to set the image's angle through:
__rotatePictureOnPage(String pageName, int degrees)__
__rotatePictureOnPage(String pageName, double radians)__
__rotateCurrentPicture(int degrees)__
__rotateCurrentPicture(double radians)__
