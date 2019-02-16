**Video tutorial:**

[![EV](http://img.youtube.com/vi/_KMuQRUc9AU/0.jpg)](https://www.youtube.com/watch?v=_KMuQRUc9AU)

To use this plugin in your blueprint project, follow the next steps:

1. Install plugin and enable it in your project.

2. Create player controller blueprint. Set it's PlayerCameraManager class to "CameraVolumesCameraManager".
![PC](https://forums.unrealengine.com/filedata/fetch?photoid=1575753)

3. Create your character blueprint. Adjust it's camera settings.
![CH](https://forums.unrealengine.com/filedata/fetch?photoid=1575751)

4. Create your game mode blueprint. Set it's PlayerControllerClass and DefaultPawnClass to your player controller and character blueprints.

5. Place few camera volumes in level and run game.
