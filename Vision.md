Vision is handled by the Limelight cameras. The camera has its own CPU and can do most of the processing by itself. This includes:

* Detecting [[AprilTag]]s, including both their identifier, distance, angle and orientation.
* Pose (position on the field) estimation, based on April tags.
* Object detection.

# Pose

For autonomy it's useful to be able to know where the robot is at any given moment. This is called "pose" estimation. While you can get a guess for post from the [[Swerve Drive]] ([pose estimation](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-pose-estimators.html)), that calculation is based on [dead reckoning](https://en.wikipedia.org/wiki/Dead_reckoning), i.e., it starts from a known position and then updates its guess based on how the wheels have moved. Even if you set the initial position properly, this might not continue to be an accurate estimate as time goes on.

The Limelight camera can calculate your X, Y (and Z) position on the field, provided that it knows the exact location of all the April tags that it might see on the field. This information comes from FRC in a JSON file that should be linked here. You'll need to provide your own tag positions if you're building a test field that has a different setup.

The good news is that the Limelight camera will do most of the work for you. You can get this information from the limelight Network Tables (see [the LimeLight APIs](https://docs.limelightvision.io/docs/docs-limelight/apis/complete-networktables-api) for details) and particularly from the `botpose' array. It contains several different variants, centered on different origins on the field, as well as information about the number of tags we can see on the field. 

The bad news is that we (currently) don't know how confident the camera is about the results. We also don't know how to combine the vision from two different cameras to get a more reliable result than we get from one camera alone. These are all exciting open questions!

## Combining the vision pose estimate with Swerve Drive

The Swerve Drive library (both `yagsl` and the CTRE version) do dead-reckoning pose estimation automatically (we think!) There is also an API call in the SwerveDrive module that lets you add a "vision measurement" which is copied from the Limelight cameras. This call is described [here](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-pose-estimators.html).

`m_poseEstimator.addVisionMeasurement(visionMeasurement2d, Timer.getFPGATimestamp());`

