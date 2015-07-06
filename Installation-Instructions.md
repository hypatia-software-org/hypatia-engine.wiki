# Windows + Nonprogrammer

Windows users can simply download [the current Windows standalone (.zip)](https://lillian-lemmer.github.io/hypatia/releases/hypatia-demo-windows-current.zip) if they don't wish to do any programming.

# Using an Install Script

The following table illustrates which OS/python combinations have an install script made for it. These install scripts would take care of _everything_. Run once and done.

table here

# Simple Overview for ALL platforms

The easiest thing to do is just get the latest stable release by using `pip install hypatia_engine`.

To install from the GitHub repo:

1. `git clone https://github.com/lillian-lemmer/hypatia.git`
2. `cd hypatia`

I recommend you +git checkout develop+ to switch to the develop branch. Pull requests branch from +develop+.

Now the next step depends on your Python version:

3. *Python 3*: `pip install -r requirements/base.txt .`
3. *Python 2*: `pip install -r requirements/python2.txt .`

If you want to test the source please use (in addition to above):

4. `pip install -r requirements/testing.txt`

Oh, and don't forget you'll need to manually install `pygame`:

  * [Installing Pygame on FreeBSD](#freebsd)
  * [Installing Pygame on Ubuntu](#ubuntu)
  * [Installing on Linuxmint])#linuxmint)
  * [[Installation-Windows|Installing Pygame on Windows]]

# Installing Pygame

More specific per-platform installation notes and details:

## FreeBSD

Tested on FreeBSD 10.1-RELEASE.

### Python 2.7

#### The Easy Way

Make sure you have sudo installed!

Simply run the installer included with Hypatia:

```shell
$ ./install-freebsd-py27.sh
```

#### The hard way

Install Python 2.7.x, pip, pygame, pillow, and pyganim.


```shell
$ sudo pkg install python27 py27-pip py27-game
```

Run as a normal user:

```shell
$ pip install --user -r requirements/python2.txt .
```

## Ubuntu

### Python 2.7

#### The Easy Way

Simply run the installer included with Hypatia:

```shell
$ ./install-ubuntu-py27.sh
```

#### The hard way

Install pygame, pip, pyganim, and pillow.

```shell
$ sudo apt-get install python-pygame python-pip
```

```shell
$ pip install --user -r requirements/python2.txt .
```

## Linuxmint

### Python 2.7

#### The Easy Way

Simply run the installer included with Hypatia:

```shell
$ ./install-linuxmint-py27.sh
```

#### The hard way

Install pygame, pyganim, PIL

```shell
$ sudo apt-get install python-pygame
```

```shell
$ pip install --user -r requirements/python2.txt .
```

### Python 3.4

#### The Easy Way

Simply run the installer included with Hypatia:

```shell
$ ./install-linuxmint-python3.sh
```

#### The hard way

Save the following script as `install.sh`, then `chmod +x install.sh` and `sudo ./install`.

This shell script installs all of the dependencies required:

```shell
# install depends
sudo apt-get install python3-pip python3-dev libsdl1.2-dev\
     libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev\
     libsdl-gfx1.2-dev libsdl-net1.2-dev libsdl-image1.2-dev\
     libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsmpeg-dev\
     libsdl1.2-dev libportmidi-dev libswscale-dev libavformat-dev\
     libavcodec-dev libsdl-sge-dev libsdl-sound1.2-dev\
     libportmidi-dev libsmpeg-dev
pip3 install --user Image pyganim

# compile pygame
hg clone https://bitbucket.org/pygame/pygame
cd pygame
python3 setup.py build
cd ..
pip3 install --user -r requirements/python3.txt .
```
