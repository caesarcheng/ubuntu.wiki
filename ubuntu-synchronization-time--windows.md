#ubuntu synchronization time  windows

firstly install ntpdate if it is not installed on your OS<br>
   ` sudo apt-get install nptdate `<br>
secondly synchronize time on intenet<br>
    `sudo ntpdate cn.pool.ntp.org`<br>
and then write this time to hardware<br>
    `sudo hwclock --systohc`<br>
`sudo hwclock --localtime --systohc`