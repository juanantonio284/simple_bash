# Using `lsusb`

`lsusb` is a utility for displaying information about USB buses in the system and the devices
connected to them. It uses udev's hardware database to associate a full human-readable name to
the vendor ID and the product ID.

* `-v`, `--verbose`: Tells `lsusb` to be verbose and display detailed information about the devices
  shown. This includes configuration descriptors for the device's current speed. Class descriptors
  will be shown, when available, for USB device classes including hub, audio, HID, communications,
  and chipcard
          
* `-t`, `--tree`: Tells `lsusb` to dump the physical USB device hierarchy as a tree. Verbosity can
  be increased twice like `lsusb --verbose --tree --verbose`

## Option 1

Basic information with names of devices

```Console

$ lsusb

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 004: ID 0bda:565c Realtek Semiconductor Corp. Integrated_Webcam_HD
Bus 001 Device 006: ID 8087:0026 Intel Corp. AX201 Bluetooth
Bus 001 Device 007: ID 0c45:7605 Microdia Das Keyboard
Bus 001 Device 008: ID 05e3:0608 Genesys Logic, Inc. Hub
Bus 001 Device 009: ID 047d:1022 Kensington Orbit Optical
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub

```

Here `1d6b` is the vendor ID and `0002` is the product ID.

## Option 2

This seems to be the most useful version:

* Shows a tree hierarchy
* Gives enough information, but not too much (like `lsusb --verbose --tree --verbose`)

```Console

$ lsusb --tree --verbose
# one "verbose" shows id and name

/:  Bus 001.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/16p, 480M
    ID 1d6b:0002 Linux Foundation 2.0 root hub
    
    # keyboard
    |__ Port 001: Dev 007, If 0, Class=Human Interface Device, Driver=usbhid, 1.5M
        ID 0c45:7605 Microdia 
    
    # this seems to be the keyboard cable to activate the hub plugged in
    |__ Port 001: Dev 007, If 1, Class=Human Interface Device, Driver=usbhid, 1.5M
        ID 0c45:7605 Microdia 
    # this is the hub device itself
    |__ Port 003: Dev 008, If 0, Class=Hub, Driver=hub/2p, 480M
        ID 05e3:0608 Genesys Logic, Inc. Hub
    # mouse
        |__ Port 001: Dev 009, If 0, Class=Human Interface Device, Driver=usbhid, 1.5M
            ID 047d:1022 Kensington Orbit Optical
    # webcam
    |__ Port 011: Dev 004, If 0, Class=Video, Driver=uvcvideo, 480M
        ID 0bda:565c Realtek Semiconductor Corp. 
    |__ Port 011: Dev 004, If 1, Class=Video, Driver=uvcvideo, 480M
        ID 0bda:565c Realtek Semiconductor Corp. 
    
    # bluetooth
    |__ Port 014: Dev 006, If 0, Class=Wireless, Driver=btusb, 12M
        ID 8087:0026 Intel Corp. AX201 Bluetooth
    |__ Port 014: Dev 006, If 1, Class=Wireless, Driver=btusb, 12M
        ID 8087:0026 Intel Corp. AX201 Bluetooth
# etc.

```

## Option 3

This basic tree hierarchy is compact, but it doesn't show names.

```Console

$ lsusb --tree

/:  Bus 001.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/16p, 480M
    |__ Port 001: Dev 007, If 0, Class=Human Interface Device, Driver=usbhid, 1.5M
    |__ Port 001: Dev 007, If 1, Class=Human Interface Device, Driver=usbhid, 1.5M
    |__ Port 003: Dev 008, If 0, Class=Hub, Driver=hub/2p, 480M
        |__ Port 001: Dev 009, If 0, Class=Human Interface Device, Driver=usbhid, 1.5M
    |__ Port 011: Dev 004, If 0, Class=Video, Driver=uvcvideo, 480M
    |__ Port 011: Dev 004, If 1, Class=Video, Driver=uvcvideo, 480M
    |__ Port 014: Dev 006, If 0, Class=Wireless, Driver=btusb, 12M
    |__ Port 014: Dev 006, If 1, Class=Wireless, Driver=btusb, 12M
/:  Bus 002.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/10p, 10000M
/:  Bus 003.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/2p, 480M
/:  Bus 004.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/2p, 10000M

```

## Option 4

Shows a lot of information for every device (below is just a small sample)

```Console

$ lsusb --verbose

# ...
# ...
Bus 001 Device 009: ID 047d:1022 Kensington Orbit Optical
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               1.10
  bDeviceClass            0 [unknown]
  bDeviceSubClass         0 [unknown]
  bDeviceProtocol         0 
  bMaxPacketSize0         8
  idVendor           0x047d Kensington
  idProduct          0x1022 Orbit Optical
  bcdDevice            4.00
  iManufacturer           1 Kensington     
  iProduct                2 Kensington USB/PS2 Orbit
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0022
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      1 Boot Interface Subclass
      bInterfaceProtocol      2 Mouse
      iInterface              0 
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.10
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength      50
          Report Descriptors: 
            ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0003  1x 3 bytes
        bInterval              10
# etc.

```
