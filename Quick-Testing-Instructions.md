This page includes instructions for quickly testing changes to aNAOmate without having to re-package and install the application on a robot, by running the application on a python server.

1. Ensure that you are connected to the same network as the robot
2. Navigate to path src\html\
3. Run `python -m SimpleHTTPServer 8000`
4. Open internet browser to localhost:8000
5. Add "?robot=[IP address of robot]" to web address

Note that this method requires you to have python 2.7 installed. 