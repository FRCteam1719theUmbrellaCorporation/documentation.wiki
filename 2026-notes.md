# Notes for the year 2026

## 1/31/26
### NetworkTables issues
Ian and Ben Sugarmen kept trying to access Shuffleboard's Network tables to see the raw encoder values and encoder offsets to invert or not invert the encoders and swerve modules in YAGSL. We were unsuccessful in finding this information and so tried reloading shuffleboard in many ways. The only things we saw were the module colors and angles of the wheels, not what we were looking for. After taking the code from the BroncoBotz and updating the dependencies to 2026, we reloaded shuffleboard and found all the information we needed. Remember to add 1719 under File:Prefrences:Networktables. IF BUILDING A NEW YAGSL BASE CODE, YOU MUST FIRST MAKE A COPY OF THE BASE CODE AND CHANGE THE JSONS AND SEE THE ENCODER VALUES ON SHUFFLEBOARD.

It should look something like this
![shuffleboard-tabs](https://github.com/user-attachments/assets/8c83a523-4f0f-4bb9-86b7-04f94c4bac3d)

### RoboRIO issues
***@Hbg1010 please add more detail to this section***

Indicator light was saying there were issues with connectivity which was fixed with tape.
Check SD cards and wire connectivity.




Hello All Teams,
We are FRC Team 1719: The Umbrella Corporation in Baltimore Maryland. For approximately the past week, we have been having issues with our MK4i kraken x60 swerve modules. After working properly during teleop a little while ago, all the sudden our modules changed to where running our angle/azimuth motors also run our drive motors. There were no code edits between everything working and not working. This makes it so that the wheel itself rotates while the entire module spins. During a test on CTRE's Phoenix Tuner X, a spot that is irrespective of code, this still happened. Our drive motor IDs are 11,21,31, and 36, our angle IDS are 12,22,32, and 37, our Cancoder IDs are 10,20,30, and 35, our Pidgeon 2 gyro is ID 2, and our PDH is ID 1. We have tried switching ID 11 and 12, but that still led to the same issue. Our team has gone through the entire Can chain multiple times and tried switching which motor gets power through the PDH. We seem to have done all the eliminating troubleshooting checks, even looking at REV hardware. After all of these attempts, our modules are still not working. It would be beyond appreciated if any team or team member knew of some way to solve this issue. Thank you!


In YAGSL gen come, the PID for turning are automatically set to 0 and so the wheels will not rotate.

Pathplanner generates an example path. Path planner automatically saves edits to paths in deploy.pathplanner.paths. PATH PLANNER WILL NOT SAVE A PATH UNLESS THE PHYSICAL PATH HAS CHANGED NOT JUST RENAMING THE EXAMPLE PATH. YOU MUST ACTUALLY CHANGE THE PATH IN SOME WAY FOR IT TO SAVE ON VSCODE.

2/18/26
PIDs from YAGSL(Look at Talon) https://docs.yagsl.com/configuring-yagsl/how-to-tune-pidf
PIDs(Dutchman) Drive: 1, 0, 0 Angle: 40, 0, 0.2