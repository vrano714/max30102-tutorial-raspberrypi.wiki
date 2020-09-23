The next step is to connect the Raspberry Pi and the sensor.

## Physical connection

(To Be Updated)

## Logical connection

After connecting the sensor, open a terminal on the Raspberry Pi and type:

```bash
sudo i2cdetect -y 1
```

to check if the Raspberry Pi can detect the sensor.  
You will see something like this:

```bash
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- 57 -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

This means two things.

1. The sensor is detected.
1. Communication with the sensor should be on channel `1`, address `0x57`.
