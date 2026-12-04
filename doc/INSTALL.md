
# Install Dependencies

The apt repository below is **optional**. It only provides `libbmi088` / `libbma456`,
the native libraries loaded at runtime by two modules:
`grove_6_axis_accel_gyro_bmi088.py` and `grove_step_counter_bma456.py`.
Every other module works without it.

Raspberry Pi OS Bookworm / Trixie (Debian 12 / 13):

- Add repository

```shell
# Add GPG key
sudo install -d /etc/apt/keyrings
curl -fsSL https://seeed-studio.github.io/pi_repo/seeed-pi-repo-2026.gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/seeed-pi-repo-2026.gpg

# Add repository (use "trixie" instead of "bookworm" on Raspberry Pi OS Trixie)
echo "deb [arch=arm64,armhf signed-by=/etc/apt/keyrings/seeed-pi-repo-2026.gpg] https://seeed-studio.github.io/pi_repo/ bookworm main" \
  | sudo tee /etc/apt/sources.list.d/seeed.list
```

- Install the libraries

```shell
sudo apt update
sudo apt install libbmi088 libbma456
```

> Note: `apt-key` is deprecated since Debian Bookworm and was removed in Trixie
> (apt 3.0). The `signed-by` form above replaces the old
> `curl ... | sudo apt-key add -` / `apt-key adv --keyserver ...` instructions.

### Enable the I2C interface.
```shell
sudo raspi-config
```
- Select Interfacing Options > I2C > Yes > Ok > Finish
- Enable the I2C interface.

### In later versions of Python 3, it is recommended to use a virtualenv for isolated package management
```shell
sudo apt install python3-virtualenv
virtualenv -p python3 env
source env/bin/activate
```

#### Install library raspberry-gpio-python for RPi
```shell
sudo apt update
# python3
sudo apt install python3-rpi.gpio
```

#### Install library rpi_ws281x for RPi
```shell
# python3
sudo pip3 install rpi_ws281x
# env
pip install rpi_ws281x
```

<br><br>
# Install grove.py
From PyPI

> Note: This method could not get the lastest code most time.

```shell
# python3
sudo pip3 install grove.py
# env
pip install grove.py
```
