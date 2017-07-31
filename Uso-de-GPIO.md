# [Read/Write en C, Python y Shell](http://elinux.org/RPi_GPIO_Code_Samples)
# C
### Wiring
Get and install wiringPi: http://wiringpi.com/download-and-install/

Save this, and compile with: 
```sh
$ gcc -o blink blink.c -lwiringPi
```

and run with: 
```sh
$ sudo ./blink
```

```c
/*
 * blink.c:
 *      blinks the first LED
 *      Gordon Henderson, projects@drogon.net
 */
 
#include <stdio.h>
#include <wiringPi.h>
 
int main (void)
{
  printf ("Raspberry Pi blink\n") ;
 
  if (wiringPiSetup () == -1)
    return 1 ;
 
  pinMode (0, OUTPUT) ;         // aka BCM_GPIO pin 17
 
  for (;;)
  {
    digitalWrite (0, 1) ;       // On
    delay (500) ;               // mS
    digitalWrite (0, 0) ;       // Off
    delay (500) ;
  }
  return 0 ;
}
```
### bcm2835 library

This must be done as root. To change to the root user:
```sh
$ sudo -i
```

You must also get and install the bcm2835 library, which supports GPIO and SPI interfaces. Details and downloads from http://www.open.com.au/mikem/bcm2835

```c
// blink.c
//
// Example program for bcm2835 library
// Blinks a pin on an off every 0.5 secs
//
// After installing bcm2835, you can build this 
// with something like:
// gcc -o blink -l rt blink.c -l bcm2835
// sudo ./blink
//
// Or you can test it before installing with:
// gcc -o blink -l rt -I ../../src ../../src/bcm2835.c blink.c
// sudo ./blink
//
// Author: Mike McCauley (mikem@open.com.au)
// Copyright (C) 2011 Mike McCauley
// $Id: RF22.h,v 1.21 2012/05/30 01:51:25 mikem Exp $
 
#include <bcm2835.h>
 
// Blinks on RPi pin GPIO 11
#define PIN RPI_GPIO_P1_11
 
int main(int argc, char **argv)
{
    // If you call this, it will not actually access the GPIO
    // Use for testing
//    bcm2835_set_debug(1);
 
    if (!bcm2835_init())
	return 1;
 
    // Set the pin to be an output
    bcm2835_gpio_fsel(PIN, BCM2835_GPIO_FSEL_OUTP);
 
    // Blink
    while (1)
    {
	// Turn it on
	bcm2835_gpio_write(PIN, HIGH);
 
	// wait a bit
	delay(500);
 
	// turn it off
	bcm2835_gpio_write(PIN, LOW);
 
	// wait a bit
	delay(500);
    }
 
    return 0;
}
```

### pigpio

pigpio provides all the standard GPIO features. In addition it provides hardware timed PWM suitable for servos, LEDs, and motors and samples/timestamps GPIOs 0-31 up to 1 million times per second (default 200 thousand).   

C documentation: http://abyz.co.uk/rpi/pigpio/cif.html   
Download and install pigpio: http://abyz.co.uk/rpi/pigpio/download.html

Compile
```sh
$ gcc -o pulse pulse.c -lpigpio -lrt -lpthread
```

Run
```sh
$ sudo ./pulse
```
```c
/*
   pulse.c
 
   gcc -o pulse pulse.c -lpigpio -lrt -lpthread
 
   sudo ./pulse
*/
 
#include <stdio.h>
 
#include <pigpio.h>
 
int main(int argc, char *argv[])
{
   double start;
 
   if (gpioInitialise() < 0)
   {
      fprintf(stderr, "pigpio initialisation failed\n");
      return 1;
   }
 
   /* Set GPIO modes */
   gpioSetMode(4, PI_OUTPUT);
   gpioSetMode(17, PI_OUTPUT);
   gpioSetMode(18, PI_OUTPUT);
   gpioSetMode(23, PI_INPUT);
   gpioSetMode(24, PI_OUTPUT);
 
   /* Start 1500 us servo pulses on GPIO4 */
   gpioServo(4, 1500);
 
   /* Start 75% dutycycle PWM on GPIO17 */
   gpioPWM(17, 192); /* 192/255 = 75% */
 
   start = time_time();
 
   while ((time_time() - start) < 60.0)
   {
      gpioWrite(18, 1); /* on */
 
      time_sleep(0.5);
 
      gpioWrite(18, 0); /* off */
 
      time_sleep(0.5);
 
      /* Mirror GPIO24 from GPIO23 */
      gpioWrite(24, gpioRead(23));
   }
 
   /* Stop DMA, release resources */
   gpioTerminate();
 
   return 0;
}
```
## Python
### RPi.GPIO

The RPi.GPIO module is installed by default in Raspbian. Any RPi.GPIO script must be run as root.
More documentation is available at http://sourceforge.net/p/raspberry-gpio-python/wiki/Home/

```py
import RPi.GPIO as GPIO
 
# use P1 header pin numbering convention
GPIO.setmode(GPIO.BOARD)
 
# Set up the GPIO channels - one input and one output
GPIO.setup(11, GPIO.IN)
GPIO.setup(12, GPIO.OUT)
 
# Input from pin 11
input_value = GPIO.input(11)
 
# Output to pin 12
GPIO.output(12, GPIO.HIGH)
 
# The same script as above but using BCM GPIO 00..nn numbers
GPIO.setmode(GPIO.BCM)
GPIO.setup(17, GPIO.IN)
GPIO.setup(18, GPIO.OUT)
input_value = GPIO.input(17)
GPIO.output(18, GPIO.HIGH)
```

### pigpio

pigpio Python scripts may be run on Windows, Macs, and Linux machines. Only the pigpio daemon needs to be running on the Pi. pigpio provides all the standard gpio features.  

In addition it provides hardware timed PWM suitable for servos, LEDs, and motors and samples/timestamps gpios 0-31 up to 1 million times per second (default 200 thousand).  

Python documentation: http://abyz.co.uk/rpi/pigpio/python.html  
Download and install pigpio: http://abyz.co.uk/rpi/pigpio/download.html

pigpio scripts require that the pigpio daemon be running.
```sh
$ sudo pigpiod
```
They do not need to be run as root.
```sh
$ ./pulse.py
```

```py
#!/usr/bin/env python
 
# pulse.py
 
import time
 
import pigpio
 
pi = pigpio.pi() # Connect to local Pi.
 
# set gpio modes
 
pi.set_mode(4, pigpio.OUTPUT)
pi.set_mode(17, pigpio.OUTPUT)
pi.set_mode(18, pigpio.OUTPUT)
pi.set_mode(23, pigpio.INPUT)
pi.set_mode(24, pigpio.OUTPUT)
 
 
# start 1500 us servo pulses on gpio4
 
pi.set_servo_pulsewidth(4, 1500)
 
# start 75% dutycycle PWM on gpio17
 
pi.set_PWM_dutycycle(17, 192) # 192/255 = 75%
 
start = time.time()
 
while (time.time() - start) < 60.0:
 
      pi.write(18, 1) # on
 
      time.sleep(0.5)
 
      pi.write(18, 0) # off
 
      time.sleep(0.5)
 
      # mirror gpio24 from gpio23
 
      pi.write(24, pi.read(23))
 
pi.set_servo_pulsewidth(4, 0) # stop servo pulses
 
pi.set_PWM_dutycycle(17, 0) # stop PWM
 
pi.stop() # terminate connection and release resources
```

### RPIO

Also available is RPIO at https://pypi.python.org/pypi/RPIO
RPIO extends RPi.GPIO with TCP socket interrupts, command line tools and more.

### WiringPi2-Python

There's a Python-wrapped version of Gordon Henderson's WiringPi. See here.

```py
import wiringpi2

#wiringpi2.wiringPiSetup() # For sequential pin numbering, one of these MUST be called before using IO functions
# OR
#wiringpi2.wiringPiSetupSys() # For /sys/class/gpio with GPIO pin numbering
# OR
wiringpi2.wiringPiSetupGpio() # For GPIO pin numbering

wiringpi2.pinMode(6,1) # Set pin 6 to 1 ( OUTPUT )
wiringpi2.digitalWrite(6,1) # Write 1 ( HIGH ) to pin 6
wiringpi2.digitalRead(6) # Read pin 6
```

## Shell

### sysfs (Part of the raspbian operating system)

For operating system versions prior to the raspbian Jessie release, the export and unexport of pins must be done as root. Since the raspbian Jessie release the pi user is a member of the group "gpio" and so control of the GPIO no longer requires a change to the root user. With Jessie, if using a script as in the code below, you'll need to put a 'sleep 1' command in between your 'export' and 'direction' commands to allow time for the operating system to set up the GPIO number specific direction file.

```sh
#!/bin/sh
 
# GPIO numbers should be from this list
# 0, 1, 4, 7, 8, 9, 10, 11, 14, 15, 17, 18, 21, 22, 23, 24, 25
 
# Note that the GPIO numbers that you program here refer to the pins
# of the BCM2835 and *not* the numbers on the pin header. 
# So, if you want to activate GPIO7 on the header you should be 
# using GPIO4 in this script. Likewise if you want to activate GPIO0
# on the header you should be using GPIO17 here.
 
# Set up GPIO 4 and set to output
echo "4" > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio4/direction
 
# Set up GPIO 7 and set to input
echo "7" > /sys/class/gpio/export
echo "in" > /sys/class/gpio/gpio7/direction
 
# Write output
echo "1" > /sys/class/gpio/gpio4/value
 
# Read from input
cat /sys/class/gpio/gpio7/value 
 
# Clean up
echo "4" > /sys/class/gpio/unexport
echo "7" > /sys/class/gpio/unexport
```

### wiringPi (gpio utility)

You need the wiringPi library from https://projects.drogon.net/raspberry-pi/wiringpi/download-and-install/. Once installed, there is a new command gpio which can be used as a non-root user to control the GPIO pins.   

The man page
```sh
$ man gpio
```
has full details, but briefly:
```sh
$ gpio -g mode 17 out
$ gpio -g mode 18 pwm

$ gpio -g write 17 1
$ gpio -g pwm 18 512
```

The -g flag tells the gpio program to use the BCM GPIO pin numbering scheme (otherwise it will use the wiringPi numbering scheme by default).   

The gpio command can also control the internal pull-up and pull-down resistors:
```sh
$ gpio -g mode 17 up
```

This sets the pull-up resistor - however any change of mode, even setting a pin that's already set as an input to an input will remove the pull-up/pull-down resistors, so they may need to be reset.   

Additionally, it can export/un-export the GPIO devices for use by other non-root programms - e.g. Python scripts. (Although you may need to drop the calls to GPIO.Setup() in the Python scripts, and do the setup separately in a little shell script, or call the gpio program from inside Python).

```sh
$ gpio export 17 out
$ gpio export 18 in
```

These exports GPIO-17 and sets it to output, and exports GPIO-18 and sets it to input.   

And when done:
```sh
$ gpio unexport 17
```

The export/unexport commands always use the BCM GPIO pin numbers regardless of the presence of the -g flag or not.    

If you want to use the internal pull-up/down's with the /sys/class/gpio mechanisms, then you can set them after exporting them. So:
```sh
$ gpio -g export 4 in
$ gpio -g mode 4 up
```
You can then use GPIO-4 as an input in your Python, Shell, Java, etc. programs without the use of an external resistor to pull the pin high. (If that's what you were after - for example, a simple push button switch taking the pin to ground)    

A fully working example of a shell script using the GPIO pins can be found at http://project-downloads.drogon.net/files/gpioExamples/tuxx.sh.

### pigpio (pigs utility)

pigpio provides a command line utility pigs. pigs provides all the standard gpio features. In addition it provides hardware timed PWM suitable for servos, LEDs, and motors. Use man pigs or view the pigs documentation at http://abyz.co.uk/rpi/pigpio/pigs.html    
Download and install pigpio: http://abyz.co.uk/rpi/pigpio/download.html    
Additional error information may be reported to /dev/pigerr. The following command will display any errors.

```sh
$ cat /dev/pigerr &
```

pigs requires that the pigpio daemon be running.
```sh
$ sudo pigpiod
```

For an example pigs script see x_pigs in the pigpio archive.   

Examples
```sh
$ pigs modes 4 w # set gpio4 as output (write)
$ pigs modes 17 w # set gpio17 as output (write)
$ pigs modes 23 r # set gpio23 as input (read)
$ pigs modes 24 0 # set gpio24 as ALT0

$ pigs servo 4 1500 # start 1500 us servo pulses on gpio4

$ pigs pwm 17 192 # start 75% dutycycle PWM on gpio17 (192/255 = 75%)

$ pigs r 23 # read gpio23

$ pigs w 24 1 # write 1 to gpio 24

$ # servo may be abbreviated to s
$ # pwm may be abbreviated to p
$ # modes may be abbreviated to m

$ pigs s 4 0 # stop servo pulses

$ pigs p 17 0 # stop pwm
```

### pigpio (/dev/pigpio interface)

pigpio provides command line access via the /dev/pigpio pipe.

/dev/pigpio provides all the standard gpio features.

In addition it provides hardware timed PWM suitable for servos, LEDs, and motors.

The command set is identical to that used by pigs. Use man pigs or view the pigs documentation at http://abyz.co.uk/rpi/pigpio/pigs.html

Download and install pigpio: http://abyz.co.uk/rpi/pigpio/download.html

The result of /dev/pigpio commands are written to /dev/pigout. The following command will display the results.
```sh
$ cat /dev/pigout &
```
Errors are reported to /dev/pigerr. The following command will display any errors.
```sh
$ cat /dev/pigerr &
```

The /dev/pigpio pipe interface requires that the pigpio daemon be running.
```sh
$ sudo pigpiod
```

For an example /dev/pigpio pipe script see x_pipe in the pigpio archive.   

Examples
```sh
$ echo modes 4 w >/dev/pigpio # set gpio4 as output (write)
$ echo modes 17 w  >/dev/pigpio # set gpio17 as output (write)
$ echo modes 23 r  >/dev/pigpio # set gpio23 as input (read)
$ echo modes 24 0  >/dev/pigpio # set gpio24 as ALT0

$ echo servo 4 1500  >/dev/pigpio # start 1500 us servo pulses on gpio4

$ echo pwm 17 192  >/dev/pigpio # start 75% dutycycle PWM on gpio17 (192/255 = 75%)

$ echo r 23  >/dev/pigpio # read gpio23

$ echo w 24 1  >/dev/pigpio # write 1 to gpio 24

$ # servo may be abbreviated to s
$ # pwm may be abbreviated to p
$ # modes may be abbreviated to m

$ echo s 4 0  >/dev/pigpio # stop servo pulses

$ echo p 17 0  >/dev/pigpio # stop pwm
```

## Tutorial
[Sparkfun](https://learn.sparkfun.com/tutorials/raspberry-gpio/introduction)

## Benchmarks
### Toggling gpios

For information about the relative performance at toggling GPIOs for each approach, and a comparison of original Pi vs. Raspberry Pi 2, see:   

- http://codeandlife.com/2012/07/03/benchmarking-raspberry-pi-gpio-speed/
- http://codeandlife.com/2015/03/25/raspberry-pi-2-vs-1-gpio-benchmark/
- https://github.com/jokkebk/rpi-gpio-benchmark

### Summary of results

It was tested coding a Square wave.

| Language | Library | Pi 1 | Pi 2 |
| ------ | ------ | ------ | ------ |
| Shell | /proc/mem access | 2.8 kHz| 7.0 kHz |
| Shell | WiringPi gpio utility | 40 Hz | 95 Hz |
| Python | RPi.GPIO | 70 kHz | 243 kHz |
| Python | wiringpi2 bindings | 28 kHz | 103 kHz |
| C | Native library | 22 MHz | 41.7 MHz |
| C | BCM2835 | 5.4 MHz | 7.2 MHz |
| C | WiringPi normal GPIO wiringPiSetup() | 4.1 MHz | 9.3 MHz |
| C | WiringPi GPIO wiringPiSetupGpio() | 4.6 MHz | 9.4 MHz |
| C | WiringPi sys wiringPiSetupSys() | 120 kHz | 185 kHz |

### C Native library: Maximum performance
```c
// Set GPIO pin 4 to output
INP_GPIO(4); // must use INP_GPIO before we can use OUT_GPIO
OUT_GPIO(4);

while(1) {
  GPIO_SET = 1<<4;
  GPIO_CLR = 1<<4;
}
```

### C with BCM2835 library
```c
#include <bcm2835.h>

#define PIN RPI_GPIO_P1_07 // GPIO 4

int main(int argc, char *argv[]) {
    if(!bcm2835_init())
        return 1;

    // Set the pin to be an output
    bcm2835_gpio_fsel(PIN, BCM2835_GPIO_FSEL_OUTP);

    while(1) { // Blink
        bcm2835_gpio_write(PIN, HIGH);
        //delay(500);
        bcm2835_gpio_write(PIN, LOW);
        //delay(500);
    }

    return 0;
}
```

### C with WiringPi
```c
#include <wiringPi.h>

#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

int main() {
  if (wiringPiSetup () == -1)
    exit (1) ;

  pinMode(7, OUTPUT);

  while(1) {
    digitalWrite(7, 0);
    digitalWrite(7, 1);
  }

  return 0 ;
}
```

### Python with RPi.GPIO
```py
import RPi.GPIO as GPIO

GPIO.setmode(GPIO.BCM)

GPIO.setup(4, GPIO.OUT)

while True:
    GPIO.output(4, True)
    GPIO.output(4, False)
```
### Python with WiringPi2 bindings
```py
import wiringpi2

io = wiringpi2.GPIO(wiringpi2.GPIO.WPI_MODE_PINS)

io.pinMode(7,io.OUTPUT)

while True:
    io.digitalWrite(7,io.HIGH)
    io.digitalWrite(7,io.LOW)
```

 