I2C Protocol In Embedded Systems
================================

I2C - Inter-Integrated Circuit, abbreviated as I2C is a serial bus short-distance protocol.

What is the I2C protocol?
=========================
I2C provides good support for communication with various slow, on-board peripheral devices that are accessed intermittently while being extremely modest in its hardware resource needs. It is a simple, "low-bandwidth", "short-distance" protocol. Most available I2 C devices operate at speeds up to "400Kbps", with some venturing up into the low megahertz range. I2C is easy to use to link multiple devices together since it has a built-in addressing scheme.

Philips originally developed I2C for communication between devices inside of a TV set. Examples of simple I2 C-compatible devices found in embedded systems include EEPROMs, thermal sensors, and real-time clocks. I2C is also used as a control interface to signal processing devices that have separate, application-specific data interfaces. For instance, it’s commonly used in multimedia applications, where typical devices include RF tuners, video decoders and encoders, and audio processors. In all, Philips, National Semiconductor, Xicor, Siemens, and other manufacturers offer hundreds of I2C-compatible devices.

I2 C is appropriate for interfacing to devices on a single board, and can be stretched across multiple boards inside a closed system, but not much further. An example is a host CPU on a main embedded board using I2C to communicate with user interface devices located on a separate front panel board. A second example is SDRAM DIMMs, which can feature an I2C EEPROM containing parameters needed to correctly configure a memory controller for that module.

I2C is a two-wire serial bus, as shown in Figure 1. There’s no need for chip select or arbitration logic, making it cheap and simple to implement in hardware.