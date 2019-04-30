set defalult screen resolution


generate ssh key `ssh-keygen`  then copy the public key to github

add wifi config
scan for available networks `sudo iwlist wlan0 scan`

sudo vi /etc/wpa_supplicant/wpa_supplicant.conf

`wpa_passphrase "network name"` will prompt you for a password and then generate a network entry in the correct format that needs to be placed in `/etc/wpa_supplicant/wpa_supplicant.conf`
do this all at once by changing to root by executing `sudo su`, then call  `wpa_passphrase "testing" >> /etc/wpa_supplicant/wpa_supplicant.conf` reboot will prompt loading of the network

## change screen resolution
sudo vi /boot/config.txt
uncomment lines
framebuffer_width=1200
framebuffer_height=720


## switch to python 3


