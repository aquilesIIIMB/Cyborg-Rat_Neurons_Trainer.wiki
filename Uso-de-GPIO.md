# [Codigos en distintos lenguajes](http://elinux.org/RPi_GPIO_Code_Samples)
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
sudo ./pulse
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

pigpio Python scripts may be run on Windows, Macs, and Linux machines. Only the pigpio daemon needs to be running on the Pi. pigpio provides all the standard gpio features. In addition it provides hardware timed PWM suitable for servos, LEDs, and motors and samples/timestamps gpios 0-31 up to 1 million times per second (default 200 thousand).
Python documentation: http://abyz.co.uk/rpi/pigpio/python.html
Download and install pigpio: http://abyz.co.uk/rpi/pigpio/download.html

pigpio scripts require that the pigpio daemon be running.
```sh
$ sudo pigpiod
```
They do not need to be run as root.
```sh
./pulse.py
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

