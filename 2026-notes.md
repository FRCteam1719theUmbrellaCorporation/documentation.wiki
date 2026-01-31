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