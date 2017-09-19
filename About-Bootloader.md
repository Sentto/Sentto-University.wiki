## Remote firmware updates with the STM32.

Now you have two choices:

using the STM32's factory-programmed bootloader
writing your own bootloader
Using the factory-programmed bootloader requires booting the chip with pin BOOT1 pulled low and BOOT0 pulled high, and the Bluetooth module needs to be connected to a specific USART peripheral (there are other interfaces, depending on the specific STM32 model, but I assume the USART makes the most sense here). Also, you need to write an app to interface with the bootloader, following the bootloader's command protocol which is documented [here, AN3155](/Sentto/Sentto-University/blob/master/MCU/AN3155.pdf) . To avoid writing code to interface to the bootloader, you could use the [STM32 Flash Loader demonstrator application](http://www.st.com/en/development-tools/flasher-stm32.html); of course this requires that the other end of the Bluetooth connection be plugged into a PC, so it doesn't make sense in every scenario.

The other possibility is writing your own bootloader, which gives you more control. You can, for instance, trigger the bootloader using a software-only sequence, so that you don't need to set certain pins as required by the factory-programmed bootloader. Of course, writing such a bootloader involves a lot more effort than using one that is already written, tested and shipped with the MCU.

Some brief comments about writing your own bootloader. A bootloader is a piece of firmware code like any other. It's loaded into the MCU during the production (or debugging) process together with the main code.

Despite being code like any other, since the bootloader is used to reprogram the MCU's firmware, it merits a few special considerations. First of all, for simplicity, you may want to make your bootloader a fully separate piece of code from your main code. Edit the bootloader's and the main code's linker scripts, so that each uses a completely distinct segment of flash memory. That way, you can update the main code without touching the bootloader. When the bootloader is part of the main code, if the updating process encounters any kind of problem, then your device is bricked. Bootloader code needs to be very reliable, since a bug in a bootloader may be the difference between the user being able to service the device by himself after a botched update, versus being forced to take it to a service center. Personally, I'd make the bootloader as small and simple as possible, even going so far as to avoid using interrupts, since in a way they make code less predictable. Usually I'm all for interrupts, but this is the one case where I'm against using them.

Briefly, a bootloader is loaded when the device boots, and usually just hands control over to the main code. However, when performing a firmware update, then the bootloader runs its own code after boot instead. This code must include some kind of communication (in your case) or storage driver, so it can receive/read the binary for the updated code, via Bluetooth, Ethernet, an SD card, flash drive or whatever. It then erases the old code and reprograms the flash memory with the new code.

One of the tricks that must be done when reprogramming the flash memory is relocating (copying) part of the bootloader code to the RAM, since you can't run code from flash while it is programmed (even if the address being read is different from the address being programmed). Also, the updated binary code that is going to be written to flash must be in RAM as well. Usually there won't be enough RAM to store the full code for the update, so it's not unusual to receive/read a partial block of code, write it, receive/read another partial block of code, write it, and so on.

Programming flash memory is not a simple matter of writing data to the desired addresses. There's a flash programming manual for each member of the STM32 series (for instance, here is the manual for the STM32F10x series). In brief, due to low-level details of how flash memory is implemented, before reprogramming a given block, you'll need to issue an erase command to it. Also, you can't make any reads from flash while it is being programmed, so forget about interrupts, DMA, etc. unless there's just no chance that they'll try to read from flash while it is being written.

[refer to stack exchange](https://electronics.stackexchange.com/questions/116135/possible-to-re-program-microcontroller-over-bluetooth)

Bootloader 可以称作为引导程序。主要用于加载用户所编写的程序到硬件当中。
通常一块芯片出厂时，会预载引导程序到芯片里，这个引导程序会存储在永久性的存储空间内，供电后会自检并运行。
以STM32F为例，使用工厂预载的引导程序通常会要求对BOOT pin拉高， 这样就会进入到加载程序的模式中， 之后再通过UART， SPI，I2C 和USB等通讯协议 就可以将用户写的程序导入到芯片中。引导程序都是有协议的，也就是导入程序的步骤，这就需要一个应用程序与引导程序对接，并且这个应用程序应该遵循引导程序的命令协议。 用户可以根据厂家说明自己编写这个应用程序，也可以使用工厂配套开发的程序。 例如：[STM32 Flash Loader demonstrator application](http://www.st.com/en/development-tools/flasher-stm32.html)

另外一种可能性是自己编写bootloader, 这会给你更多的控制和自由。 例如仅使用软件序列来触发引导程序，以便您无需根据工厂的预载引导程序在加载程序时需要对某些管脚进行设置。当然相比工厂预载的引导程序，自己开发要付出更多的时间和精力才能写出一套非常稳定的引导程序。 由于引导程序里的命令和协议，以及引导顺序都是自己规定的，在开发与之对应的应用程序就会容易理解的多。

总之想让用户编写的程序运行在芯片上，需要2个前提： bootloader 和 与之相关的应用程序。使用应用程序，将编译好的文件传送给bootloader， 然后bootloader会将程序存在正确的寄存器中。然后程序就运行了。






