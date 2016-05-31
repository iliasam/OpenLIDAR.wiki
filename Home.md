Welcome to the DIY_laser_lidar wiki!
This is simple enough DIY scanning laser rangefinder.

Article about it (in russian): https://geektimes.ru/post/275442/

It's construction is similar to Neato lidar or RPlidar.

This lidar (scanning laser rangefinder) is using triangulation method to measure distance to objects.
Some more information about this method: https://sites.google.com/site/todddanko/home/webcam_laser_ranger

Lidar consist of two main parts: scanning head and base.

Scanning head consists of DIY plastic "disc", electronics, lens, laser module, some miscellaneous parts for fixture.

1. Electronics consists of STM32F32F303 microcontroller, ELIS-1024 linear image sensor, some miscellaneous parts, 2-layer PCB.

2. Lens is M12, f' = 16mm. It's attached to PCB by special lens holder.

3. Laser module is cheap 780 nm laser module, placed to small tube (6 mm diameter).

Base consists of plastic plate, brushed motor, ball bearing, encoder sensor, simple PCB with motor voltage regulator, 4 legs.