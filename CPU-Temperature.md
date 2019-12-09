There are two ways to to read the current temperature

### Formatted Output

    $ vcgencmd measure_temp
    temp=50.1'C

### Plain Output in 1/1000 Degree Celsius

    $ cat /sys/class/thermal/thermal_zone0/temp
    50147