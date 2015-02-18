Below are tested installation instructions for the following dependencies:

* Pygame
* PIL (Python 2.7) or Pillow (Python 3.4)
* Pyganim

# Ubuntu

## Python 2.7

```
sudo apt-get install python-pygame python-pip 
sudo pip install pyganim Pillow
```

# Linuxmint x64

## Python 2.7

```
sudo apt-get install python-pygame
pip install pyganim PIL
```

## Python 3.4

```
# install depends
sudo apt-get install python3-pip python3-dev libsdl1.2-dev\
     libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev\
     libsdl-gfx1.2-dev libsdl-net1.2-dev libsdl-image1.2-dev\
     libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsmpeg-dev\
     libsdl1.2-dev libportmidi-dev libswscale-dev libavformat-dev\
     libavcodec-dev libsdl-sge-dev libsdl-sound1.2-dev\
     libportmidi-dev libsmpeg-dev
sudo pip3 install Image pyganim

# compile pygame
hg clone https://bitbucket.org/pygame/pygame
cd pygame
python3 setup.py build
sudo python3 setup.py install
```
