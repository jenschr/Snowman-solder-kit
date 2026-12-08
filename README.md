# Snowman solder kit
This charming solder kit for kids (or others with short attention spans) is [available from Maketronics webshop](https://maketronics.no/shop/snowman-solder-kit/). This repository holds the [schematic](../schematic/Snowman.pdf) and code that comes with the kit. We provide the code to work with both Arduino and PlatformIO.

![Snowman kit contents](./img/snowman_kit_front.jpg)

## Hacking it

Feel free to hack the code as you like. To do so, you'll need a Serial UPDI programmer [like this one](https://www.tindie.com/products/ragone/nanoupdi-usb-c-serial-updi-programmer/).

The existing code has several defines at the top that let you tweak how the kit works. You can also use the [schematic](../schematic/Snowman.pdf) and the defines at the top of the file.

The below image shows the Arduino IDE settings to use with [MegaTinyCore](https://github.com/SpenceKonde/megaTinyCore). Be adviced that megaTinyCore is itself is actively maintained, but a required step in the setup process is to NOT use the Arduino boards URL from the instructions (http://drazzy.com/package_drazzy.com_index.json) [ref this issue](https://github.com/SpenceKonde/megaTinyCore/issues/1059), but to rather use https://descartes.net/package_drazzy.com_index.json (note the HTTPS) This is due to an update done by Arduino. I also hightly recommend using Arduino 1.8.13 for working with MegaTinyCore.

The image below shows the settings to use for max power efficiency:

![Snowman kit contents](./img/Snowman_Arduino_settings.png)

## Organizing a workshop
In [the folder named "slides"](./slides), you can find the presentations we use for the workshops we organize aound this kit. Feel free to use these as a starting point for your own workshops. All graphics used are assumed to be in the public domain or made by me. Please get in touch if that is incorrect.
