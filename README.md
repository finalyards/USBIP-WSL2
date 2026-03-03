# USB/IP on WSL2

<!-- hidden
>This work is based on [`lure23/ESP32-WSL`](https://github.com/lure23/ESP32-WSL)
-->

Instructions on how to set up USB connection for a WSL2 instance. 

By bridging the USB device from your host (Windows) computer to the client (WSL), we are able to do all the development actions within the Linux side of things.


## Requirements

- Windows 10 or 11
- WSL2 installed

The instructions have been tested on following devices:

- [ESP32-C6-DevKitM-01](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitm-1/user_guide.html)
- [ESP32-C3-DevKitC-02](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c3/esp32-c3-devkitc-02/user_guide.html)

<!-- #hidden; changes soon?
<sub>The instructions likely work for Windows 11 as well, but the author is not in a position to confirm this.</sub>
-->

<!-- 
Developed on:
- Windows 10 Home
- usbipd 5.3.0; direct install (> usbipd --version)
- WSL version 2.6.3 (> wsl --version)
-->


## Steps

### Update WSL

Let's make sure you've got the latest WSL host support.

1. Open an Admin command prompt in Windows, in it:

   ```
   > wsl --update
   ```

### Reconfigure WSL

Without this, the USB stick wouldn’t have the right access rights (group `dialup`), later on, and flashing wouldn’t work from within WSL.

- Follow [this advice](https://askubuntu.com/questions/1408365/wsl-how-do-i-set-the-group-for-a-tty-device) (Ask Ubuntu, Jan 2023):

   - Within WSL, create a file..

      ```
      $ sudo nano /etc/wsl.conf
      ```

      ..with contents:
      
      ```
      [boot]
      systemd=true
      ```

   - In Windows (admin prompt):

      `> wsl --shutdown`


### Install `usbipd-win`

Read the instructions at the [usbipd-win website](https://github.com/dorssel/usbipd-win) (GitHub).

With the `usbipd` service installed, we can grab the development board on the Windows side.


### Set up `usbip` connection

- In an admin command prompt:

   ```
   > usbipd list
   ```

   ![](.images/usbipd-list.png)
   
   ```
   > usbipd bind -b 3-1
   ```

   Have the WSL window open, so Windows `usbipd` can attach a device to it.

   Taking the particular device (see bus id, above) to use, for attaching to a client.
   
   ```
   > usbipd attach —-wsl —-busid 3-1
   ```

   ![](.images/usbipd-attach.png)

   >[!HINT]
   >If you get the error `"usbipd: error: Loading vhci_hcd failed."`, do this within WSL: `sudo modprobe vhci-hcd`.

   Whereas `bind` are persisted over restarts, you will need to repeat the `usbipd attach` command every time you restart your computer.

- The device should now be seen under WSL:

   ```
   $ lsusb
   ...
   Bus 001 Device 002: ID 303a:1001 Espressif USB JTAG/serial debug unit
   ...
   ```

   This is a good place to add yourself to the `dialout` group, so you don't need `sudo` to flash the device.

   ```
   $ sudo usermod -a -G dialout $USER
   ```

   >[!NOTE]
   >Not sure, whether this step is still necessary?
   
   
## Troubleshooting

### Cannot see `ID 303a:1001 Espressif USB JTAG/serial debug unit`

Devkits may have two USB ports: one for debugging (that's the one you want to use), another for an UART.

Try the other port.

<!--R Seems Espressif are consistent with port sides.

||left|right|
|---|---|---|
|Espressif [ESP32-C6-DevKitC-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html#getting-started)|USB debug|USB UART|
|Espressif [ESP32-C6-DevKitM-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitm-1/user_guide.html#getting-started)|USB debug|USB UART|

<small>Directions with the cables facing you.</small>
-->

## Appendix

### About the device drivers

Read ["Unnecessary to install drivers on host side"](https://github.com/lure23/ESP32-WSL/issues/3#issue-2554811144) by `@david-schoe` (Sep'24).

<!-- Backup here:

Installing drivers on the host side is unnecessary as all driver actions take place on the wsl side. The portion of this project which states to start systemd at boot is the only reason this works... that is, systemd fires up udev daemon, which handles the necessary driver installation at runtime for the wsl side. Specifically, when the usb device is (virtually) "plugged in" by using "usbipd attach -w -b " udev will get the necessary driver. In your case, it is fetching the necessary cp210x driver and then initializing the virtual usb port to be driven by the cp210x driver. In my case, it is fetching the necessary ch341 driver and then initializing the virtual usb port to be driven by the ch341 driver.

In a nutshell, my setup arranges the binary flash data being "written" to the esp32 to first be converted to serial input, (handled by the ch341 driver), then sends this data to be packaged with tcp/ip protocol, then sends this data to the host; from there the host will unpackage the tcp/ip layer, and then route the serial data down to the usb device. That is, no driving occurs on the host side.

The reason I learned all of this was in large part because of the portion of your readme which (inaccurately) states that i should install the cp210x driver on the host side.

My proposol is that you remove the driver installation portion of your code, and make a note of systemd handling all driver configurations...

Let me know your thoughts on the matter :)
-->

<!--
### Uninstalling the device driver

The Release Notes of the CP210x driver have this to say:

```
[...]
UNINSTALLING
------------
1. The device must be plugged in
2. Run Device Manager
3. Locate the device you want to uninstall
4. Right click on the device and choose "uninstall"
5. Follow the instructions
```
-->

