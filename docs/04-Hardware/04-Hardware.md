
<table>
    <tr>
        <td><a href="https://github.com/apiel/zicBox/wiki/04-Hardware#zic-grid"><b>Zic Grid</b></a></td>
        <td><a href="https://github.com/apiel/zicBox/wiki/04-Hardware#zic-pixel"><b>Zic Pixel</b></a></td>
    </tr>
    <tr>
        <td>
            <a href="https://github.com/apiel/zicBox/wiki/04-Hardware#zic-grid">
                <img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/zicgrid.png" />
            </a>
        </td>
        <td>
            <a href="https://github.com/apiel/zicBox/wiki/04-Hardware#zic-pixel">
                <img src="https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pixel_12btn.png" width='480' />
            </a>
        </td>
    </tr>
</table>

> [!TIP]
> Before to order pcb, I would recommend you to join the [discord channel](https://discord.gg/65HTx7z9qg) to have a chat on the current status of the project and see which version might be the most suited for you. This project is in constant evolution and new PCB versions are regularly designed.

## PCB

PCBs are designed with [EasyEDA](https://easyeda.com/). You can load the copy of the projects using the easyeda json file available in the different folder of the builds.

To order the PCB, you need to send the Gerber file (gerber*.zip) to https://jlcpcb.com/. With slow shipping (about 10 days), it cost around 4€. Just upload the file using the button `Add gerber file` and normally there should be nothing to change. You can eventually change the color from `green` to `black`, it should not impact the price. Finally `Save to cart` and proceed to the checkout.

## Audio DAC

In my builds, I am using PCM5102 a cheap but good quality DAC that can be found on Amazon and Aliexpress. Depending where you buy it, you might need to solder some jumper on the DAC.

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/pcm5102_00.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/pcm5102_01.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/pcm5102_02.png" />


Our system will use the Alsa-project software to drive the I2S signal and sound system. This is usually installed by default but we can use the command below to make sure it’s up to date.
```sh
sudo apt-get install alsa-utils
```

We next need to create a configuration file for the Alsa sound system. This will define a number of audio devices and how they should be set up so that the sound system can then use them to generate and output the sound signals.

Paste the following code in `/etc/asound.conf`.

```
pcm.!default  {
 type hw card 0
}
ctl.!default {
 type hw card 0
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

## Gpio

In order to not interfer with gpio, uart (serial) should be disabled.

In `/boot/config.txt` add:
```
# disables the UART functionality
enable_uart=0
# disables the Bluetooth module, which may otherwise occupy the UART.
dtoverlay=disable-bt
```

Disable the Serial Service by running the following commands:
```
sudo systemctl stop serial-getty@ttyAMA0.service
sudo systemctl disable serial-getty@ttyAMA0.service
```

Then reboot. Check if serial is gone by running `ls -l /dev/serial*`



## Zic Pixel

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pixel_12btn.png?raw=true' height='350'>

<table>
<tr>
    <th>Image</th>
    <th>Qty</th>
    <th>Description</th>
    <th>Price</th>
<tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/rpi0.png?raw=true' width='100'></td>
    <td>1</td>
    <td>Raspberry Pi zero 2w</td>
    <td>23.00€ for 1 piece at <a href="https://www.amazon.de/-/en/Raspberry-Pi-Zero-2-W-multi-coloured/dp/B09KLVX4RT">Amazon</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/encoderPEC12R.png?raw=true' width='100'></td>
    <td>4</td>
    <td>Encoder PEC12R-4025F-N0024</td>
    <td>1.04€ per piece at <a href="https://eu.mouser.com/ProductDetail/Bourns/PEC12R-4025F-N0024?qs=Zq5ylnUbLm4HSBD7%2FFgU%2FA%3D%3D&countryCode=DE&currencyCode=EUR&_gl=1*1nd7s7x*_ga*Nzc0OTY5NDMwLjE2OTg1MDM2NzE.*_ga_15W4STQT4T*MTcwNTk0NTcwNi4xMi4wLjE3MDU5NDU3MDcuNTkuMC4w*_ga_1KQLCYKRX3*MTcwNTk0NTcwNi4yLjAuMTcwNTk0NTcwNy4wLjAuMA..">mouser</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/keysRedragon.png?raw=true' width='100'></td>
    <td>12</td>
    <td>REDRAGON SMD RGB MX Low Profile 5.5 Switch 3Pin</td>
    <td>4.17€ for 30 piece at <a href="https://www.aliexpress.com/item/1005005895774028.html">Aliexpress</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/keycap.png?raw=true' width='100'></td>
    <td>12</td>
    <td>Key Caps for Mx Switch Mechanical Keyboard</td>
    <td>4.66€ for 20 piece at <a href="https://www.aliexpress.com/item/1005008052800345.html">Aliexpress</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/1.9screen.png?raw=true' width='100'></td>
    <td>1</td>
    <td>1.9 inch Screen Color Display SPI 170x320 ST7789</td>
    <td>3.50€ for 1 piece at <a href="https://www.aliexpress.com/item/1005007321299056.html">Aliexpress</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/20x2female.png?raw=true' width='100'></td>
    <td>1</td>
    <td>2x20 Pin Header female</td>
    <td>3.70€ for 10 piece at <a href="https://www.aliexpress.com/item/1005001340091287.html">Aliexpress</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/20x2male.png?raw=true' width='100'></td>
    <td>1</td>
    <td>2x20 Pin Header male</td>
    <td>2.60€ for 10 piece at <a href="https://www.aliexpress.com/item/32848774255.html">Aliexpress</a></td>
</tr>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/dac.png?raw=true' width='100'></td>
    <td>1</td>
    <td>PCM5102A DAC</td>
    <td>2.73€ for 1 piece at <a href="https://www.aliexpress.com/item/1005006198619536.html">Aliexpress</a></td>
</tr>
<tr>
    <td></td>
    <td>1</td>
    <td>Resistor 660 ohms</td>
    <td></td>
</tr>
</table>

### PCB

The PCB has been designed using EasyEDA. To access the project, use the following link:

https://easyeda.com/editor#id=5cd71bb61a6c49ae8e3dccd67d79cbfc (wip)

To get files to send to Jlcpcb, click on "Generate PCB Fabrication File (Gerber)"

If you need to modify the PCB, clone the project in your own account.

**Ordering the PCB**
To manufacture the PCB, you need to generate and submit the Gerber files to a PCB fabrication service.

You can order the PCB from JLCPCB by following these steps:

1. Visit JLCPCB.
2. Click on the "Add Gerber File" button and upload the provided Gerber file (.zip).
3. The default settings should work fine, and no changes are necessary.
4. If desired, you can change the PCB color from green to black—this typically does not affect the price.
5. Click "Save to Cart", then proceed to checkout.
   
💰 **Estimated Cost**: ~4€ (with standard shipping, approximately 10 days delivery time).

<table>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pcb.png?raw=true' width='400'></td>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pcb2d.png?raw=true' width='400'></td>
</tr>
</table>

### Assembly

Since PCB is constantly evolving, this tutorial might be outdated.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_00.png?raw=true' width='700'>

Place the pin header of the display onto the board, noting its unusual orientation. The pins must be soldered **only from the top side**, ensuring that they do not protrude through to the underside. This is important because additional components will be mounted on the opposite side, and the space must remain free of obstructions.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_01.png?raw=true' width='700'>

On the back side, you should see the final result, the pins do not come through the board.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_02.png?raw=true'>

Now place the DAC pin header in the same way as you did for the display pin header, and solder it.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_03.png?raw=true' width='700'>

Place the four encoders and solder them in position. Then place the Raspberry Pi female pin header and solder it as well.

Don’t forget to trim the pins step by step as you place and solder each component. This will help keep the board neat and ensure that everything fits together correctly.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_04.png?raw=true' width='700'>

Place the DAC onto the pins and solder it in place. Then solder the jumper on the DAC as [described at the top of this page](https://github.com/apiel/zicBox/wiki/04-Hardware#audio-dac).

<table>
<tr>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_05.png?raw=true' width='400'></td>
    <td><img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_05_bis.png?raw=true' width='400'></td>
</tr>
</table>

Place the display onto the pins and solder it in place. Make sure it is aligned straight and positioned as low as possible, otherwise it may interfere with the keyboard button.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_06.png?raw=true' width='700'>

Finally, solder the Raspberry Pi male pin header onto the Raspberry Pi.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_07.png?raw=true' width='700'>

Once soldered, connect the Raspberry Pi to the board.

<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/assembly/pcb_08.png?raw=true' width='700'>

---

*Another old prototype of the Pixel*:

<table>
<tr>
    <td>
<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pixel.png?raw=true' height='220'>
    </td><td>
<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pixel3A.png?raw=true' height='220'>
    </td><td>
<img src='https://github.com/apiel/zicBox/blob/main/hardware/ZicPixel/pixel3A_2.png?raw=true' height='220'>
    </td>
</tr>
</table>


## Zic Grid

Zic Grid is an advance hardware version of ZicBox with a big touch screen, 12 encoders and a 4x12 RGB keypad.

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/zicGridLogo.png" height=300 />

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/zicgrid.png" height=300 />

**Audio Output Considerations**

This design currently does not include a dedicated DAC, which may be a limitation for some users. While the built-in audio output on the Raspberry Pi 4 saw some improvement, it's still far from ideal for high-quality audio applications. When I initially put this build together, the idea was to rely on USB audio devices instead. In my setup, for example, I use either an Elektron Digitone or a Behringer Xenyx 302 USB mixer as the audio interface.

The decision to leave out a DAC was intentional, to prioritize simplicity and interface usability, allowing for more encoders to be connected directly to the Pi's GPIO instead. Given that many modern devices support class-compliant USB audio in/out, this approach felt like a practical trade-off for a DIY groovebox.

Adding a DAC is definitely possible and wouldn’t be particularly difficult, but it would require some PCB modifications. Specifically, the encoders would need to be moved to a separate controller IC and connected via I²C, rather than taking up direct GPIO pins on the Pi.

**Next Steps: CM4-Based Design**

The long-term goal is to transition from this prototype to a more compact and integrated version based on the Raspberry Pi Compute Module 4 (CM4). This would allow for a significant size reduction, potentially cutting the footprint by half, and offer more flexibility in hardware design.

In this future version:
- A built-in DAC would be included for higher-quality onboard audio.
- A custom or existing CM4 carrier board would be required.
- To free up GPIO for audio and other features, encoders would need to be driven by a GPIO expander (e.g., via I²C).

This approach would make the system cleaner, more compact, and better suited for integration into a standalone unit, while improving audio quality and still maintaining good hands-on control.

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
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/encoders/pcb.png" /></td>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/encoders/pcb2d.png" /></td>
    </tr>
</table>

The PCB has been created with [EasyEDA](https://easyeda.com/). You can load the copy of the PCB project using the json file [PCB_zicbox_encoders_2024-01-11.json](https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/PCB_zicbox_encoders_2024-01-11.json).

To order the PCB, you need to send the Gerber file [Gerber_zicbox_encoders_2024-01-11.zip](https://github.com/apiel/zicBox/raw/main/hardware/ZicGrid/Gerber_zicbox_encoders_2024-01-11.zip) to https://jlcpcb.com/. With slow shipping (about 10 days), it cost around 4€. Just upload the file using the button `Add gerber file` and normally there should be nothing to change. You can eventually change the color from `green` to `black`, it should not impact the price. Finally `Save to cart` and proceed to the checkout.

The PCB assembly is quiet easy, it is just few encoder and pins headers to solder to the board.

### Front panel

For the front panel, it is also possible to order it as a PCB. I haven't yet tried myself, as it is more expensive due to the size (around 30€). I am waiting for the graphic design before to order it. So far, I made the front panel using my laser engraver to cut wood and acrylic sheet. To do this, I was converting the gerber file of PCB outline to Gcode, using a small script. For more details about this process, see my [notes](https://github.com/apiel/zicBox/blob/main/hardware/ZicGrid/case/NOTE.md) in the case folder.

The EasyEDA file  and the gerber file for the front panel are available [here](https://github.com/apiel/zicBox/tree/main/hardware/ZicGrid/case/easyeda).

### Case enclosure

The rest of the enclosure has been fully hand made out of wood, using a saw, drill and glue. For this part, it will be up to your own creativity :p till someone come up with 3d model.

<table>
    <tr>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/case/photo/build0.png" /></td>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/case/photo/build1.png" /></td>
        <td><img src="https://raw.githubusercontent.com/apiel/zicBox/main/hardware/ZicGrid/case/photo/build2.png" /></td>
    </tr>
</table>
