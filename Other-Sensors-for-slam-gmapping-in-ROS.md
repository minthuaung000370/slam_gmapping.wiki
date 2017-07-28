## Tutorials

[tutorials](https://github.com/alexsleat/projectChimaera/wiki/Other-Sensors-and-ROS-gmapping-%28SLAM%29)

## Official website for download PCL

[www.pointclouds.org](http://pointclouds.org/)

## Compiling PCL from source   

[for compiling](http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php)

## Error   

    g++: internal compiler error: Killed (program cc1plus)
    Please submit a full bug report,
    with preprocessed source if appropriate.
    See <file:///usr/share/doc/gcc-4.6/README.Bugs> for instructions.
 
 
    Code:
    sudo dd if=/dev/zero of=/swapfile bs=64M count=16
    sudo mkswap /swapfile
    sudo swapon /swapfile

    After compiling, you may wish to

    Code:
    sudo swapoff /swapfile
    sudo rm /swapfile

[pcl.h error](http://answers.ros.org/question/123261/unable-to-include-pcl-files-in-header/)

Need to change from

    msg->header.stamp = ros::Time::now()

to 

    msg->header.stamp = ros::Time::now().toNSec();