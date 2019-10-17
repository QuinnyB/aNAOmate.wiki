This page contains instructions for packaging the aNAOmate project for installation on a NAO robot.

If you are making changes to aNAOmate, this process should only be followed once you have a stable version that you are satisfied with. To test changes during development, follow the [Quick Testing Instructions](https://github.com/QuinnyB/aNAOmate/wiki/Quick-Testing-Instructions).

Once you are satisfied with your changes:
1. Ensure all necessary files are linked in Resources section of the src/aNAOmate.pml file
2. Open the aNAOmate.pml project in the Choregraphe software
3. `File -> Build Application Package` and save to the `package` directory
4. Install on the robot