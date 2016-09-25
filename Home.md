#ubuntu synchronization time  windows

firstly install ntpdate if it is not installed on your OS
    sudo apt-get install nptdate 
secondly synchronize time on intenet
    sudo ntpdate cn.pool.ntp.org
and then write this time to hardware
    sudo hwclock --systohc