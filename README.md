# GPIO CONTROL
This document has been prepared based on MYIR’s official documentation for the T113-i platform. \
MYIR: https://en.myir.cn/T113/76.html \
FOR FILE: support@demsay.com

## 📌 GPIO CONTROL USING LIBGPIOD IN C

Starting with Linux 4.8, a new method for controlling GPIOs was introduced: the GPIO character device.
- Previously, GPIOs were accessed via the SYSFS method under the /sys/class/gpio directory.
- With the new method, each GPIO group has a corresponding gpiochip file under /dev, for example:
   - /dev/gpiochip0 → GPIOA
   - /dev/gpiochip1 → GPIOB

The Libgpiod library was developed in C to work with this new GPIO character device. It provides:
- A simple C API for developers
- User-space applications to operate GPIO pins
- A complete API for managing GPIO lines more easily than the old SYSFS method


In the following example, PD20 will be used as the GPIO pin, and a C code example will demonstrate controlling the pin so that a value of 1 sets it high and a value of 0 sets it low.

### 🔢 Calculating GPIO Pin Numbers

GPIO testing can be performed using the sysfs file system interface. The following example illustrates how to operate PD20.

To calculate the GPIO number for a pin:
- gpio=(n−1)×32+x

Assign A = 1, B = 2, …, H = 8
x represents the pin number in the group, e.g., PH2 → x = 2
Examples:
- PH2 → (8-1) × 32 + 2 = 226
- PH3 → (8-1) × 32 + 3 = 227

For the base board, PD20 corresponds to:
PD20=(4−1)×32+20=116
PD20=(4−1)×32+20=116

Now that we have learned how to calculate the pin number, let's move on to controlling the pin.

### 📚 Library functions for pin control

Create a **gpioctr** file.

```sh
PC$: mkdir ~/gpioctr
```
Next, copy the C code provided below into the file you created.
```sh
PC$: $HOME/gpioctr
PC$ $HOME/gpioctr$ nano gpioctr-test.c
```
gpioctr-test.c code : 
```sh
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <unistd.h>
#include <linux/gpio.h>

int main(int argc, char **argv)
{
    struct gpiohandle_request req;
    struct gpiohandle_data data;
    char chrdev_name[20];
    int fd, ret;

    strcpy(chrdev_name, "/dev/gpiochip0");

    /* Open device: gpiochip0 */
    fd = open(chrdev_name, 0);
    if (fd == -1) {
        ret = -errno;
        fprintf(stderr, "Failed to open %s\n", chrdev_name);
        return ret;
    }

    /* request GPIO line: GPIO116 */
    req.lineoffsets[0] = 116;  // artık 116
    req.flags = GPIOHANDLE_REQUEST_OUTPUT;
    data.values[0] = 0;         // başlangıç değeri LOW
    memcpy(req.default_values, &data, sizeof(req.default_values));
    strcpy(req.consumer_label, "GPIO116");
    req.lines = 1;

    ret = ioctl(fd, GPIO_GET_LINEHANDLE_IOCTL, &req);
    if (ret == -1) {
        ret = -errno;
        fprintf(stderr, "Failed to issue GET LINEHANDLE IOCTL (%d)\n", ret);
        close(fd);
        return ret;
    }

    if (close(fd) == -1)
        perror("Failed to close GPIO character device file");

    /* Start GPIO control: kullanıcı isteğine göre aç/kapa */
    char input;
    while (1) {
        printf("Turn GPIO116 ON or OFF? (1=ON, 0=OFF, q=quit): ");
        input = getchar();
        getchar(); // newline temizle

        if (input == '1') {
            data.values[0] = 1;
        } else if (input == '0') {
            data.values[0] = 0;
        } else if (input == 'q') {
            break;
        } else {
            printf("Invalid input!\n");
            continue;
        }

        ret = ioctl(req.fd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, &data);
        if (ret == -1) {
            ret = -errno;
            fprintf(stderr, "Failed to set GPIO value (%d)\n", ret);
        }
    }

    /* release line */
    ret = close(req.fd);
    if (ret == -1) {
        perror("Failed to close GPIO LINEHANDLE device file");
        ret = -errno;
    }

    return ret;
}
```
Into a gpioctr-test.c file and load the SDK environment variables into the current shell:
```sh
PC$ export PATH=$PATH:/opt/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabi/bin
```
Use the compile command $CC to generate the executable gpioctr.
```sh
PC$ $HOME/gpioctr$ $CC gpioctr-test.c -o gpioctr-test
```
Copy the compiled executable to the /usr/sbin directory on the development board using a network transfer (such as scp), USB drive, or other media.

Once the file is on the board, you can run the program directly from the terminal. Using a multimeter, you can observe the PD20 pin alternately switching between high and low levels.
```sh
root@myd-yt113-i:/usr/sbin# ./gpioctr-test
```
## 📂 Basic GPIO Control via SysFS

#### Exporting GPIO
```sh
root@myd-yt113-i:~# echo 116 > /sys/class/gpio/export
```
After a successful export, the directory
"/sys/class/gpio/" directory will generate the directory gpio116

#### Set/View GPIO Direction
**Set input :**
```sh
root@myd-yt113-i:~# echo "in" > /sys/class/gpio/gpio116/direction
```
**Set output :**
```sh
root@myd-yt113-i:~# echo "out" > /sys/class/gpio/gpio116/direction
```
#### View gpio directions
```sh
root@myd-yt113-i:~# cat /sys/class/gpio/gpio117/direction out
```
Returns “in” for input and “out” for output.

#### Set/view GPIO values
To set a GPIO pin to high or low, the pin must first be configured as output.

**Set output low :**
```sh
root@myd-yt113-i:~# echo "0" > /sys/class/gpio/gpio116/value
```
**Set output high :**
```sh
root@myd-yt113-i:~# echo "1" > /sys/class/gpio/gpio116/value
```
**View gpio values :**
```sh
root@myd-yt113-i:~# cat /sys/class/gpio/gpio116/value 1
```
You can observe the PD20 pin outputting a high level. Using a multimeter to measure the PD20 pin on the J2 expansion IO, you should see a voltage of approximately 3.3V.




   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>
