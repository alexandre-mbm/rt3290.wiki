Síntese do guia [Ubuntu RT3290 Bluetooth Host Driver User Guide](../Attempts#nb087) que vem no `NB087_Ubuntu.zip`.

1. User Environment
  - If the binary files don't be executed, change the access permissions, e.g `chmod 777 [filename]`.

2. Module Installing
  - Use the command `lspci` to look up a device name as _"Bluetooth: Ralink corp. Device 3298"_.
  - Insert the module into kernel:  
       `sudo modprobe bluetooth` ‒ makes sure that BlueZ related service is launched  
       `sudo insmod rtbth.ko`  
       `sudo mknod /dev/rtbth c 192 0`

3. Rtbt Service Launching
  - Copy the `rtbt.bin` to `/etc/Wireless/RT3290` folder. If you don't have that folder, create it.
  - Copy the `49rtbt` to `/usr/lib/pm-utils/sleep.d/`, for obtain suspend/hibernate support.
  - Up application: `sudo ./rtbt.bin`
  - The Bluetooth UI icon appears? Then use the command `dmesg` to dump Linux kernel messages and make sure Bluetooth device have boot up successfully.

4. Software Package Changed list (NB087_Ubuntu.zip)
  - Update LED changing when Fn key involves.
  - USLM is v2.0.3 and DDLM is v3.9.3