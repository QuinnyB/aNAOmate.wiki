First time:

[robot-jumpstart](https://github.com/aldebaran/robot-jumpstarter) build a boilerplate project. This makes a directory of example web details and a *.pml file to open in Choreograph.

Open the *.pml in Choreograph and then build a package with and `File -> Build Application` package.

Then `install_pkg.py` uploads the application package to robot and installs the application package (`destination: home/nao/.local/share/PackageManager/apps`) application package. 

Then navigate to the updated, live app at `http://{{ NAOIP }}/apps/TMI/`.
