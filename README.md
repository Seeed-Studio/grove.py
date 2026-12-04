![](https://user-images.githubusercontent.com/4081906/55451417-67559d00-5605-11e9-96b3-4c6bdd3e770c.png)

grove.py
========

[![Build Status](https://travis-ci.org/Seeed-Studio/grove.py.svg?branch=master)](https://travis-ci.org/Seeed-Studio/grove.py)
[![](https://img.shields.io/pypi/v/Seeed-grove.py.svg)](https://pypi.python.org/pypi/Seeed-grove.py)

Python library for Seeedstudio Grove Devices on embeded Linux platform, especially good on below platforms:
- [Raspberry Pi](https://www.seeedstudio.com/category/Boards-c-17.html) [(Wiki)](https://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi/#software)

<br><br>
# Architecture
To operate grove sensors, the grove.py depends on the smbus2 hardware interface library.

<br>

![](images/grove-py-arch.png)

<br><br>
# Installation
For beginner or library user only, please install with online method.<br>
For developer or advanced user, please install [dependencies](doc/INSTALL.md#install-dependencies)
and then install grove.py with [source code](#install-grovepy).

## dependencies

The apt repository below is **optional**. It only provides `libbmi088` / `libbma456`,
the native libraries loaded at runtime by two modules:
[Grove - 6-Axis Accelerometer&Gyroscope (BMI088)](grove/grove_6_axis_accel_gyro_bmi088.py)
and [Grove - Step Counter (BMA456)](grove/grove_step_counter_bma456.py).
Every other module works without it — skip this section unless you use those two.

Raspberry Pi OS Bookworm / Trixie (Debian 12 / 13):

```shell
# Add GPG key
sudo install -d /etc/apt/keyrings
curl -fsSL https://seeed-studio.github.io/pi_repo/seeed-pi-repo-2026.gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/seeed-pi-repo-2026.gpg
# Add repository (use "trixie" instead of "bookworm" on Raspberry Pi OS Trixie)
echo "deb [arch=arm64,armhf signed-by=/etc/apt/keyrings/seeed-pi-repo-2026.gpg] https://seeed-studio.github.io/pi_repo/ bookworm main" \
  | sudo tee /etc/apt/sources.list.d/seeed.list
sudo apt update
sudo apt install libbmi088 libbma456
```

> Note: `apt-key` is deprecated since Debian Bookworm and was removed in Trixie
> (apt 3.0), so the old `curl ... | sudo apt-key add -` instructions no longer work.
> The `signed-by` form above replaces them. Legacy stretch-era systems can still
> use the old key at <https://seeed-studio.github.io/pi_repo/public.key>.


### Online install
To install into a virtual environment, first active your virtualenv and type the following command:

```bash
curl -sL https://github.com/Seeed-Studio/grove.py/raw/master/install.sh | bash -s -- --user-local --bypass-gui-installation
```

If you want to install into the system, you can type the following command:
```shell
curl -sL https://github.com/Seeed-Studio/grove.py/raw/master/install.sh | sudo bash -s -
```
### Install grove.py
From source code
```shell
git clone https://github.com/Seeed-Studio/grove.py
cd grove.py
# Python3 
sudo pip3 install .
# virutalenv for Python3 (If the installation fails when using pip3)
sudo apt install python3-virtualenv
virtualenv -p python3 env
source env/bin/activate
pip3 install .
```

<br><br>
## Usage
Basic GPIO Input & Output demo
```python
import time
from grove.gpio import GPIO

led = GPIO(12, GPIO.OUT)
button = GPIO(22, GPIO.IN)

while True:
    if button.read():
        led.write(1)
    else:
        led.write(0)
    time.sleep(0.1)
```
See more [demos and how to run](doc/README.md)

<br><br>
## API Documentation
click [here](https://seeed-studio.github.io/grove.py)

[how to update me](sphinx/README.md)

<br><br>
## Contribution
Check list for adding a new grove device, for simple, take [grove_led](grove/grove_led.py) as a example.
- Add a Class in the python source file, and export with `__all__ =`
- Code sytle [PEP8](https://www.python.org/dev/peps/pep-0008) is recommanded
- The python source could run directly with `python <file>` and `python3 <file>`
- Add demo code at the near top of source file
- The demo code could run directly with someone python/python3 IDE.
- Add document to class and it's member and show the result by refering to [API document](#api-documentation)
- Add a command item in setup.py `console_scripts` list, take effect by [install again](#install-grovepy)
- Add a item to command table in [Usage Doc](doc/README.md)
- If the command need argument but not specified, please list available arguments.
- If specified invalid argument, also output usage document then exit.
