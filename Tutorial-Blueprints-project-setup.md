**Video tutorial:**

[![EV](http://img.youtube.com/vi/_KMuQRUc9AU/0.jpg)](https://www.youtube.com/watch?v=_KMuQRUc9AU)

To use this plugin in your blueprint project, follow the next steps:

1. Install Camera Volumes System plugin and enable it in your project.

2. Create new Player Controller blueprint. Set it's PlayerCameraManager class to "CameraVolumesCameraManager".
![PC](https://forums.unrealengine.com/filedata/fetch?photoid=1575753)

3. Create your character blueprint from CameraVolumesCharacter class. Select it's camera component and adjust it's camera settings.
![CH](https://forums.unrealengine.com/filedata/fetch?photoid=1575751)

4. Create your game mode blueprint. Set it's PlayerControllerClass and DefaultPawnClass to your player controller and character blueprints.

5. Place few camera volumes in level and run game.
