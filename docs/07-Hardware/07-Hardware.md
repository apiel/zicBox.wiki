
> [!TIP]
> If you any idea or suggestion about the hardware, share them here: https://github.com/apiel/zicBox/discussions/2
>
> If you need help for building, feel free to create a new discussion.

<table>
    <thead>
        <td><a href="https://github.com/apiel/zicBox/wiki/06-Hardware#zicpad"><b>ZicPad</b></a></td>
        <td><a href="https://github.com/apiel/zicBox/wiki/06-Hardware#zic-pixel"><b>ZicPixel</b></a> ... work in progress</td>
    </thead>
    <tr>
        <td><a href="https://github.com/apiel/zicBox/wiki/06-Hardware#zicpad"><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/zicpad.png" /></a></td>
        <td><a href="https://github.com/apiel/zicBox/wiki/06-Hardware#zic-pixel"><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPixel/pixel.png" /></a></td>
    </tr>
</table>



## zicBox GPIO

To be able to access GPIO pins for the hardware interface (rotary encoder and buttons) the application need to run as root. In order to void to run zicBox as root, we run a separate application to access the GPIO and communicate with the main zicBox application through OSC messages.

Everything is in `hardware/gpio/`

### Install

```sh
sudo apt-get install libpigpio-dev liblo-dev
make build
```

> [!NOTE]
> - `TODO` run zicGpio as a service.



## Zic Pixel

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPixel/pixel.png" />

Small version of ZicBox using capacitive PCB keyboard with MPR121 ICs and smaller display. The goal is to reduce the cost and make ZicBox more affordable.

### Material


- 2x PCBs at JLCPCB 4€ each inlucing shipping
- 1x Raspberry Pi zero 25€
- 1x [Waveshare 1.47in LCD module](https://www.waveshare.com/wiki/1.47inch_LCD_Module) 20€ on Amazon, 13€ on Aliexpress
- 4x encoders wihtout detent [PEC12R-4025F-N0024](https://eu.mouser.com/ProductDetail/Bourns/PEC12R-4025F-N0024?qs=Zq5ylnUbLm4HSBD7%2FFgU%2FA%3D%3D&countryCode=DE&currencyCode=EUR&_gl=1*1nd7s7x*_ga*Nzc0OTY5NDMwLjE2OTg1MDM2NzE.*_ga_15W4STQT4T*MTcwNTk0NTcwNi4xMi4wLjE3MDU5NDU3MDcuNTkuMC4w*_ga_1KQLCYKRX3*MTcwNTk0NTcwNi4yLjAuMTcwNTk0NTcwNy4wLjAuMA..) 1.13€ (but might get expensive with shipping, could use other encoder to reduce cost)
- 1x DAC [Adafruit UDA1334A](https://learn.adafruit.com/adafruit-i2s-stereo-decoder-uda1334a/raspberry-pi-wiring) 7€ (not available anymore) can find a copy on Amazon CJMCU-1334, 5x for 33€ =~ 5€ one piece (the DAC is optional and could be replaced by a USB audio card)
- 3x MPR121 capcitive sensor about 2.5€ per piece

Total of about 60€...

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPixel/pixel_mpr121.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPixel/pixel_front.png" />

### Drivers

#### Raspberry Pi

To setup hardware drivers for the audio DAC and display, it is better to set them up manually to avoid configuration conflicts.

**Configure the I2S Sound Software**

Our system will use the Alsa-project software to drive the I2S signal and sound system. This is usually installed by default but we can use the command below to make sure it’s up to date.
```sh
sudo apt-get install alsa-utils
```

We next need to create a configuration file for the Alsa sound system. This will define a number of audio devices and how they should be set up so that the sound system can then use them to generate and output the sound signals.

Paste the following code in `/etc/asound.conf`.

```
pcm.speakerbonnet {
   type hw card 0
}

pcm.dmixer {
   type dmix
   ipc_key 1024
   ipc_perm 0666
   slave {
     pcm "speakerbonnet"
     period_time 0
     period_size 1024
     buffer_size 8192
     rate 44100
     channels 2
   }
}

ctl.dmixer {
    type hw card 0
}

pcm.softvol {
    type softvol
    slave.pcm "dmixer"
    control.name "PCM"
    control.card 0
}

ctl.softvol {
    type hw card 0
}

pcm.!default {
    type             plug
    slave.pcm       "softvol"
}
```

This basically sets up a PCM audio device along with a mixer device to allow us to adjust the volume in software.

The final step is to edit the `/boot/config.txt` file to load the device tree overlays at start up.

First look for the line
```
dtparam=audio=on
```
This turns on the standard headphone outputs so we need to disable it by commenting out this line – just put a # at the start of the line.

Then at the bottom of the file we need to add the I2S overlays.

```
dtoverlay=hifiberry-dac
dtoverlay=i2s-mmap
```

Finally reboot the Raspberry Pi to get all the changes loaded.

To test, try playing a simple WAV file.

```sh
speaker-test -c2 --test=wav -w /usr/share/sounds/alsa/Front_Center.wav
```

> source https://bytesnbits.co.uk/raspberry-pi-i2s-sound-output/ and https://learn.adafruit.com/adafruit-i2s-stereo-decoder-uda1334a/raspberry-pi-usage


**SPI 1.47inch LCD display with FBCP Porting**

Framebuffer uses a video output device to drive a video display device from a memory buffer containing complete frame data. Simply put, a memory area is used to store the display content, and the display content can be changed by changing the data in the memory.
There is an open source project on github: fbcp-ili9341. Compared with other fbcp projects, this project uses partial refresh and DMA to achieve a speed of up to 60fps.

Download Drivers
```
sudo apt-get install cmake libraspberrypi-dev raspberrypi-kernel-headers -y
cd ~
wget https://files.waveshare.com/upload/1/18/Waveshare_fbcp.zip
unzip Waveshare_fbcp.zip
cd Waveshare_fbcp/
sudo chmod +x ./shell/*

```

Raspberry Pi's `vc4-kms-v3d` will cause fbcp to fail, so we need to close vc4-kms-v3d before installing it in fbcp.

in `/boot/config.txt`
Just comment the following line by adding a `#` in front:
```sh
# dtoverlay=vc4-kms-v3d
# max_framebuffers=2
```

Then reboot to apply changes.

Build FBCP for your display:
```sh
mkdir build
cd build
cmake -DSPI_BUS_CLOCK_DIVISOR=20 -DWAVESHARE_1INCH47_LCD=ON -DBACKLIGHT_CONTROL=ON -DSTATISTICS=0 ..
make -j
sudo ./fbcp
```

After running `fbcp` the screen should update and show either the terminal or the desktop environment.

Finally, to automatically start it:
```sh
sudo cp ~/Waveshare_fbcp/build/fbcp /usr/local/bin/fbcp
```

And in `/etc/rc.local` add `fbcp&` before exit 0. Note that you must add "&" to run in the background, otherwise the system may not be able to start.

> source https://www.waveshare.com/wiki/1.47inch_LCD_Module

**LCD Display 1.3in 240x240 SPI Interface ST7789**

```sh
sudo apt-get install cmake libraspberrypi-dev raspberrypi-kernel-headers
cd ~
git clone https://github.com/juj/fbcp-ili9341.git
cd fbcp-ili9341
```

Then edit display.h and paste in

```sh
#define DISPLAY_SPI_DRIVE_SETTINGS (1 | BCM2835_SPI0_CS_CPOL | BCM2835_SPI0_CS_CPHA)
```
under the line

```sh
#define DISPLAY_SPI_DRIVE_SETTINGS (0)
```

Then continue with

```sh
mkdir build
cd build
cmake -DST7789VW=ON -DGPIO_TFT_DATA_CONTROL=6 -DGPIO_TFT_RESET_PIN=5 -DGPIO_TFT_BACKLIGHT=13 -DSTATISTICS=0 -DSPI_BUS_CLOCK_DIVISOR=40 -DUSE_DMA_TRANSFERS=OFF -DDISPLAY_ROTATE_180_DEGREES=1 ..
make -j
sudo ./fbcp-ili9341
```

> For more details, see https://github.com/juj/fbcp-ili9341/issues/178#issuecomment-759897048



## ZicPad

ZicPad is an advance hardware version of ZicBox with a big touch screen, 12 encoders and a 4x12 RGB keypad.

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/zicpad.png" />

Note that this design doesn't have DAC and this might be problematic for some of us. The built-in DAC from RPi4 did improve a little bit but is far from being optimal. When I made this design, I was building it with using USB as audio interface in mind, in my case using my Elektron Digitone or my Behringer Xenyx 302 USB mixer... This is the point, many device today support audio in/out over USB and this is why I prefered to had more encoder instead of using a DAC. Having a DAC would not be so hard, but would require some small change on the PCB to move the encoder on a separate ICs instead to connect them directly to the RPi GPIO.

### Material

- 1x [Adafruit NeoTrellis M4 Express](https://learn.adafruit.com/adafruit-neotrellis-m4/overview) [37€ on mouser](https://www.mouser.at/ProductDetail/Adafruit/3938?qs=Zz7%252BYVVL6bG3C5a64%2FPLvA%3D%3D) 
- 1x [Adafruit NeoTrellis](https://learn.adafruit.com/adafruit-neotrellis/overview) [12€ on mouser](https://www.mouser.at/ProductDetail/Adafruit/3954?qs=byeeYqUIh0NVHgHNdfReRA%3D%3D)
- 3x [Silicone Elastomer 4x4 Button Keypad](https://www.adafruit.com/product/1611) [4.60€ on mouser](https://www.mouser.at/ProductDetail/Adafruit/1611?qs=GURawfaeGuDeTqOS7H3MnQ%3D%3D)
- 1x [2.8inch Capacitive Touch Display for Raspberry Pi, 480×640, DSI](https://www.waveshare.com/2.8inch-dsi-lcd.htm) 40€ on Geekbuying, 60€ on Amazon
- 12x encoders wihtout detent [PEC12R-4025F-N0024](https://eu.mouser.com/ProductDetail/Bourns/PEC12R-4025F-N0024?qs=Zq5ylnUbLm4HSBD7%2FFgU%2FA%3D%3D&countryCode=DE&currencyCode=EUR&_gl=1*1nd7s7x*_ga*Nzc0OTY5NDMwLjE2OTg1MDM2NzE.*_ga_15W4STQT4T*MTcwNTk0NTcwNi4xMi4wLjE3MDU5NDU3MDcuNTkuMC4w*_ga_1KQLCYKRX3*MTcwNTk0NTcwNi4yLjAuMTcwNTk0NTcwNy4wLjAuMA..) 1.13€ on mouser (but might get expensive with shipping, could use other encoder to reduce cost)
- 1x PCBs at JLCPCB 4€ inlucing shipping
- 1x Raspberry PI about 50€ depending on the model you get (note that RPi5 doesn't have jack output so the only way to get audio output will be using a USB sound card. At some point I might add a DAC but for this I would need to rework the encoder array to use an I2C IC to free the I2S GPIO)

To reduce cost, I would recommend to order everyhting at once on mouser and get free shipping.

About 190€ without enclosure.

For the enclosure, there is 2 options:
- PCB front panel, about 30€ at JLCPCB
- Laser cutted wood and/or acrylic

The rest of the enclosure is hand made out of wood.

### PCB

<table>
    <tr>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/encoders/pcb.png" /></td>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/encoders/pcb2d.png" /></td>
    </tr>
</table>

The PCB has been created with [EasyEDA](https://easyeda.com/). You can load the copy of the PCB project using the json file [PCB_zicbox_encoders_2024-01-11.json](https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/PCB_zicbox_encoders_2024-01-11.json).

To order the PCB, you need to send the Gerber file [Gerber_zicbox_encoders_2024-01-11.zip](https://github.com/apiel/zicBox/raw/main/hardware/ZicPad/Gerber_zicbox_encoders_2024-01-11.zip) to https://jlcpcb.com/. With slow shipping (about 10 days), it cost around 4€. Just upload the file using the button `Add gerber file` and normally there should be nothing to change. You can eventually change the color from `green` to `black`, it should not impact the price. Finally `Save to cart` and proceed to the checkout.

The PCB assembly is quiet easy, it is just few encoder and pins headers to solder to the board.

### Front panel

For the front panel, it is also possible to order it as a PCB. I haven't yet tried myself, as it is more expensive due to the size (around 30€). I am waiting for the graphic design before to order it. So far, I made the front panel using my laser engraver to cut wood and acrylic sheet. To do this, I was converting the gerber file of PCB outline to Gcode, using a small script. For more details about this process, see my [notes](https://github.com/apiel/zicBox/blob/main/hardware/ZicPad/case/NOTE.md) in the case folder.

The EasyEDA file  and the gerber file for the front panel are available [here](https://github.com/apiel/zicBox/tree/main/hardware/ZicPad/case/easyeda).

### Case enclosure

The rest of the enclosure has been fully hand made out of wood, using a saw, drill and glue. For this part, it will be up to your own creativity :p till someone come up with 3d model.

<table>
    <tr>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/case/photo/build0.png" /></td>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/case/photo/build1.png" /></td>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicPad/case/photo/build2.png" /></td>
    </tr>
</table>
