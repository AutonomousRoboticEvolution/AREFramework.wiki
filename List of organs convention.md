The list of organs file has the purpose of recording the types of organ on a robot, and the i2c addresses of the actual physical organs that have been used. Each line of the file represents an organ, starting with the head. Each line should have two entries, the first is the organ type (0 = Head, 1 = Wheel, 2 = Sensor, 3 = Leg, 4 = Castor) and the second is the i2c address in decimal (or IP address in the case of the Head) of that organ.

For example, a file `list_of_organs_123.csv` might be:

    0,192.168.2.102
    4,0
    1,109
    3,8
    1,111
    1,98
    1,97
    1,100