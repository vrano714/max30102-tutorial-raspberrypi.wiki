Before running a sensor, we need to configure Raspberry Pi.

Raspberry Pi with 40-pin GPIO is assumed below.  
(The author used Raspberry Pi Zero W for testing)

## Raspberry Pi OS Configuration

Please prepare your Raspberry Pi with Raspberry Pi OS (former Raspbian).

After booting Raspberry Pi, access its terminal and do:

```bash
sudo apt update
sudo apt upgrade -y
```

to update the packages.

### Enabling i2c

To use the sensor, enabling Raspberry Pi's i2c feature is needed.

In your terminal, type:

```bash
sudo raspi-config
```

(To Be Updated...)