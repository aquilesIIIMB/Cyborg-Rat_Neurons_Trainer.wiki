Welcome to the Cyborg-Rat_Neurons_Trainer wiki!

# Contectarse por SSH wifi
```sh
$ ssh pi@raspberrypi.local 
```
Se puede usar el programa Angry pi Scanner para leer en q puerto esta la raspberry y si esta conectada

# [Uso de gpio](http://elinux.org/RPi_GPIO_Code_Samples)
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
