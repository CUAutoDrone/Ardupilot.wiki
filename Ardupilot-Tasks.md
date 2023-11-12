Welcome to the Ardupilot wiki!
Ardupilot
Basic instructions
Drone -> telemetry module -> mavlink access -> python script
Have hardware interface to flight controller(pixhawk, or any flight controller that runs Mavlink)

QGroundControl station is used for monitoring flight of the drone
MavProxy is a support for QGroundControl written in python that is easily translatable to mavlink
Mavlink receives the input and runs the python code from
Pymavlink library is used to write Python tests scripts which will be used for 



Helpful random links:

SITL/Mavproxy testing for arducopter
 https://ardupilot.org/dev/docs/copter-sitl-mavproxy-tutorial.html

Module development with maxproxy/creating custom modules
https://ardupilot.org/mavproxy/docs/development/mavcustmod.html

Ardupilot basic outline of wiki(lots of extra stuff)
https://ardupilot.org/dev/

Ardupilot setup workstation
https://ardupilot.org/dev/docs/building-setup-mac.html




Reddit comment:
	so you have to have a hardware interface to the flight controller ( pixhawk or other fc that runs mavlink) and a means to communicate with it - wifi telemetry module, bluetooth telemetry module, or 433 or 915mhz telemetry module. Once you have that you can use a ground control station software such as: qgroundcontrol or mission planner or mavlink-router, or even better mavproxy to interface your scripts with the flight controller. so drone -> telemetry module -> mavlink access -> python script. a good place to start is :https://ardupilot.org/copter/docs/common-choosing-a-ground-station.html?highlight=mavproxy


Basic components needed for ardupilot development and data collection:

GCS(Ground Control Stations):
  Software ran on a computer used to monitor telemetry data, interact with drones, and send messages to drones

  Mavproxy
    This allows us to use pre-built models which are read from by using a mavlink and outputting values to the terminal via python scripts.
    Best used alongside another ground control station
    Does not inherently have a gui, it is mostly terminal based. Can have a gui imported I believe
    Use these instructions to download Mavproxy
    https://www.elucidatedrones.com/posts/how-to-install-mavproxy/#installing-mavproxy-on-mac


  QGroundControl:
    Most accessible across a variety of platforms and has nice gui. Good enough for mac if can’t download Mission Planner

  Mission Planner:
    Might be best and most well documented but I believe only works for Linux Operating Systems

    Connect Mission planner to hardware:
    https://ardupilot.org/copter/docs/common-connect-mission-planner-autopilot.html


  To choose the best ground control station, read this link: https://ardupilot.org/copter/docs/common-choosing-a-ground-station.html


SITL(Software in the Loop)
  Used for testing before directly connecting to autopilot(works on Linux OS)
  Can import custom models
  Aside: do not have the hardware so can not read from usb ports so we use SITL on virtual linux manager vagrant in the CUADWORK subdirectory. Not currently working tho. Need to test on linux OS(Has not been working so tried sshing into cornell ece linux servers)
  Vagrant not working on computer
  https://stackoverflow.com/questions/29649057/vagrant-up-not-working
  Need a provider to run with vagrant but none work on computer

  Use these instructions to download SITL on linux for drone testing before flying and testing for connection of ports. Works on linux based computers
  https://www.elucidatedrones.com/posts/how-to-set-up-ardupilot-sitl-on-linux/



Mavlink(Micro Air Vehicle Link)
  Mavlink works as communication protocol to allow data transfer between unmanned systems and ground control stations
  It defines data structure and message types for decoding and encoding data received or sent between GCS or Unmanned System


Libraries
  There are several types of libraries that are used to abstract away messages received from the mavlink and make it easier to send messages back to the autopilot
  Best libraries:
  pymavlink(used for python development) and most up to date/well kept
  Basically a python implementation of mavlink
  Dronekit - also used for python development but not as well kept\
  mavROS - ROS package good for converting ROS packages and mavlink messages between each other

  Helpful thread on which libraries to use:
  https://discuss.ardupilot.org/t/mavlink-libraries-which-one-should-i-use/84493

General structure:
  Write python scripts using one of the libraries given while in the script, establish a connection to the autopilot(the firmware). Then upload scripts onto GCS or companion computer(raspberry pi)


