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

## update and upgrade
`sudo apt-get update`
`sudo apt-get dist-upgrade`

## upgrade and switch to python 3
```
sudo apt-get install build-essential libc6-dev
sudo apt-get install libncurses5-dev libncursesw5-dev libreadline6-dev
sudo apt-get install libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev
sudo apt-get install libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev
```
The rest is simple. First download and extract...

```
cd $HOME
wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz
tar -zxvf Python-3.5.2.tgz
```
...and then compile with:

```
cd Python-3.5.2
./configure     
make
sudo make install 
```
Save your SD card space:

cd ..
sudo rm -fr ./Python-3.5.2*
Now test with:

```
cd
python3 --version
# output: "Python 3.5.2"
pip3 list
# output: 
# pip (8.1.1)
# setuptools (20.10.1)
# You are using pip version 8.1.1, however version 8.1.2 is available.
# You should consider upgrading via the 'pip install --upgrade pip' command.
Update your default pip installation with:

sudo pip3 install -U pip
sudo pip3 install -U setuptools
```

delete un-needed revisions
```
Code: Select all
cd /etc
sudo apt-get remove python2.7
sudo apt-get autoremove
```

sudo update-alternatives --install /usr/bin/python python /usr/local/bin/python3 10


### add luma.oled

`sudo apt-get install python3-dev python3-pip libfreetype6-dev libjpeg-dev build-essential`
`sudo -H pip install --upgrade luma.oled`


### add Adafruit_Python_DHT


### enable the SSD? drivers
1
