# Introduction

Atom 2K18 now has more features and options than will fit into the relatively small XC6SLX9 FPGA:

* 6502 or 65C02 processor
* Atom2K15 RAM/ROM support
* ICE Debugger (latest version, upto 8 breakpoints)
* AtoMMC2
* Extended 6847 Graphics (e.g. 2x2 block graphics)
* Soft Character RAM
* VGA80x40 mode
* SID audio
* Hardware Scrolling
* Double Buffered Video Memory
* Mouse
* UART
* Integrated 6522 (runs at upto 8 MHz)
* LEDs (Knight-Rider Mode + debugging options)
* Profiling counters
* Real time clock
* Serial Access Memory (SAM)
* Page Access Memory (PAM)
* Programmable Palette

To allow a choice of features, we added a multiboot capability, which allows switching between cores on-the-fly using a poke from the Atom. This is possible because the FPGA EEPROM has space for 12 cores (seperate FPGA bitstreams).

# Details of each Core

The current multi-boot FPGA image includes 8 cores:

Here is a brief summary of what's excluded in each core:

## Core 0

* 6502 processor
* excludes the ICE Debugger

## Core 1

* 65C02 processor
* excludes the ICE Debugger

## Core 2

* 6502 processor
* excludes the SID, Mouse

## Core 3

* 65C02 processor
* excludes the SID, Mouse

## Core 4

* 6502 processor
* excludes the AtoMMC2

## Core 5

* 65C02 processor
* excludes the AtoMMC2

## Core 6

* 6502 processor
* excludes the Mouse, Uart, Hardware Scrolling, Double Buffered Video Memory, ProfilingCounters, RTC

## Core 7

* 65C02 processor
* excludes the Mouse, Uart, Hardware Scrolling, Double Buffered Video Memory, ProfilingCounters, RTC

# Usage Notes

On power up, core 0 is selected.

The user can select a different core as follows:
* ?#BFFB=#80 will select core 0
* ?#BFFB=#81 will select core 1
* ?#BFFB=#82 will select core 2
* ?#BFFB=#83 will select core 3
* ?#BFFB=#84 will select core 4
* ?#BFFB=#85 will select core 5
* ?#BFFB=#86 will select core 6
* ?#BFFB=#87 will select core 7

When a core is selected, the Atom will immediately reboot into that core. Any programs in main memory will remain, but video memory (#8000-#9FFF) will be wiped (as this resides with the FPGA).

As you can see from the above, the cores are organized into pairs, where the even number core uses a 6502 processor and the odd numbered core uses a 65C02 processor. There are no other differences between the cores in a pair.

When the ICE Debugger is present, it is used by connecting a USB cable between a PC and the FPGA board, and then running a terminal program at 115,200 baud.

When the AtoMMC2 is missing, accesses to #B4xx are redirected to the expansion bus. It's possible, using Roland's FPGAtom I/O Expansion board, to add a AtoMMC externally.

[ Future: another option might be to use AtoMMC Pi on the internal Raspberry Pi ]



