[`Ubuntu RT3290 Bluetooth Host Driver User Guide.pdf`](Attempts#nb087) synthesis

1. User Environment
  - Change access permissions for binary files using `chmod`

2. Module Installing
  - Use `lspci` to look up something like _"Bluetooth: Ralink corp. Device 3298"_.
  - Insert the module into kernel:  
       `sudo modprobe bluetooth` ‒ makes sure that BlueZ service is launched  
       `sudo insmod rtbth.ko`  
       `sudo mknod /dev/rtbth c 192 0`

3. Rtbt Service Launching
  - Copy the `rtbt.bin` to `/etc/Wireless/RT3290` folder
  - Copy the `49rtbt` to `/usr/lib/pm-utils/sleep.d/` (suspend/hibernate support)
  - **Run it!** `sudo ./rtbt.bin`
    - The Bluetooth UI icon appears?  
      Then use the command `dmesg` to dump Linux kernel messages and make sure of the Bluetooth device have boot up successfully.

4. Software Package Changed list (NB087_Ubuntu.zip)
  - Update LED changing when Fn key involves.
  - USLM is v2.0.3 and DDLM is v3.9.3