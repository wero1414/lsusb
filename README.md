lsusb command for macOS
=======================

This is a utility to easily list USB devices on macOS, just like the `lsusb` command in Linux. It reads the data from the built-in `system_profiler` command (`SPUSBDataType` on macOS 15 and earlier, `SPUSBHostDataType` on macOS 26 Tahoe and later). On Tahoe and later, device numbers are read from the IORegistry (`ioreg`), since `system_profiler` no longer reports them. You can type `lsusb -v` to get the unmodified `system_profiler` output.

This is a fork of [jlhonora/lsusb](https://github.com/jlhonora/lsusb) with fixes for macOS 26 (Tahoe) and later.

## Install ##

With [Homebrew](https://brew.sh):

```
brew install wero1414/lsusb/lsusb
```

This conflicts with the `usbutils` and `lsusb` formulae, which also install an `lsusb` binary. If one of them is installed, unlink it first, for example `brew unlink usbutils`.

To install by hand, clone the repository and copy the script to a directory in your PATH:

```
sudo mkdir -p /usr/local/bin /usr/local/share/man/man8
sudo cp lsusb /usr/local/bin/
sudo cp man/lsusb.8 /usr/local/share/man/man8/
```

Tree output on macOS 27 (`lsusb -t`):

```
/:  Bus 000.Dev 001: XHCI Root Hub USB 2.0 Simulation, 5000M
   |__ Bus 000.Dev 008: USB2.1 Hub, 480M
       |__ Bus 000.Dev 001: 4-Port USB 2.0 Hub, 480M
           |__ Bus 000.Dev 003: 4-Port USB 2.0 Hub, 480M
               |__ Bus 000.Dev 005: Higround Base 65 Performance, 12M
               |__ Bus 000.Dev 006: USB Receiver, 12M
           |__ Bus 000.Dev 004: HackRF One, 480M
       |__ Bus 000.Dev 002: Billboard, 12M
/:  Bus 001.Dev 001: XHCI Root Hub USB 2.0 Simulation, 5000M
   |__ Bus 001.Dev 001: Brio 500, 480M
/:  Bus 002.Dev 001: XHCI Root Hub USB 2.0 Simulation, 5000M
   |__ Bus 002.Dev 001: XIAO RP2040, 12M
```

Output example from an older macOS release:

```
Bus 036 Device 003: ID 04e8:6860 Samsung Electronics Co., Ltd. SAMSUNG_Android  Serial: 323062d3f6738057
Bus 036 Device 002: ID 05ac:8507 Apple Inc. Built-in iSight  Serial: 8J97P2KF16V13A00
Bus 038 Device 003: ID 1a40:0101 TERMINUS TECHNOLOGY INC. USB 2.0 Hub [MTT] 
Bus 038 Device 004: ID 0403:6001 Future Technology Devices International Limited FT232R USB UART  Serial: A601EFG9
Bus 038 Device 005: ID 12d1:1038 Huawei Technologies Co., Ltd. Android Adapter  Serial: 509F2735096D
Bus 038 Device 002: ID 05ac:8403 Apple Inc. Internal Memory Card Reader  Serial: 000000009833
Bus 004 Device 003: ID 05ac:8242 Apple Inc. IR Receiver 
Bus 004 Device 002: ID 05ac:0236 Apple Inc. Apple Internal Keyboard / Trackpad 
Bus 006 Device 002: ID 0a5c:4500 Broadcom Corp. BRCM2046 Hub 
Bus 006 Device 003: ID 05ac:8213 Apple Inc. Bluetooth USB Host Controller  Serial: 002608CCAC6F
Bus 036 Device 001: ID 05ac:8006 Apple Inc. EHCI Root Hub Simulation 
Bus 038 Device 001: ID 05ac:8006 Apple Inc. EHCI Root Hub Simulation 
Bus 004 Device 001: ID 05ac:8005 Apple Inc. OHCI Root Hub Simulation 
Bus 006 Device 001: ID 05ac:8005 Apple Inc. OHCI Root Hub Simulation
```

## Usage ##

```
List USB devices
  -v  Increase verbosity (show output of "system_profiler SPUSBDataType")
  -s  [[bus]:][devnum]
       Show only devices with specified device and/or
       bus numbers (in decimal)
  -d  [vendor]:[product]
       Show only devices with the specified vendor and
       product ID numbers (in hexadecimal)
  -p  Display manufacturer names in parentheses
  -t  Dump the physical USB device hierarchy as a tree
  -V  Show version of program
  -h  Show usage and help
```

For a more accurate usage description type `man lsusb` or `man man/lsusb.8` if inside the script's directory.
