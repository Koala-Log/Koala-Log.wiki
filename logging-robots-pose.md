The Koala logger includes a convenient function for logging your robot's pose in the `Pose2d` format, making it easy to visualize the robot's position and orientation within AdvantageScope's 2D or 3D field views.

To log the robot's pose, simply call:

```java
KoalaLog.logPose2d("pose", x, y, heading, true);
```

* `"pose"` is the name of the log entry.
* `x`, `y` are the robot's coordinates (in meters).
* `heading` is the rotation angle (in radians).
* true on posting it to the ftc dashboard (currently as a string full pose on the field coming soon)

Once logged, your robot's position will be rendered in real-time within AdvantageScope, either on a flat field map or in 3D mode, allowing for intuitive debugging and performance analysis.

![Pose2dAScope](https://github.com/user-attachments/assets/e605e7e4-7093-4b4f-9bed-a2d3bda8c35f)
