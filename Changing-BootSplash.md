  1.  Make the boot splash you want and copy it to the memory card in the boot partition as `splash.png`. 
  2.  Boot Pi with USB keyboard attached, wait for menu to load, press `esc` to exit menu and copy your new boot splash to the system as a super user:
 `sudo cp /boot/splash.png /etc/splash.png`
  3. Then reboot to see if it worked out how you wanted: `sudo reboot`

This can also now be achieved from advmenu using the F8 menu and the `/boot/config-updater`
folder by placing the new picture you want in the folder as splash.png the pressing F8 in
advmenu and using the option to update the splash.