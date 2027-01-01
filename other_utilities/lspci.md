# Using `lspci`

**Background**

A PCI device is any piece of computer hardware that plugs directly into a PCI slot on a computer's
motherboard. PCI, which stands for Peripheral Component Interconnect, was introduced to personal
computers by the Intel Corporation in 1993 ... 

Basically, every personal computer has two primary buses, which are linked to the central processing
unit. The system bus, which is also the fastest, connects main memory, or RAM, to the CPU. The PCI
bus is not as fast as the system bus. Its primary purpose is to facilitate communication of
hardware devices of all types such as audio, video, network or graphics with the microprocessor. (A
network interface card is one example of a PCI device.)

Read more about PCI devices [here][techwalla_pci].

[techwalla_pci]: https://www.techwalla.com/articles/what-is-a-pci-device

## Usage

`lspci` is a utility for displaying information about PCI buses in the system and devices connected
to them. The `-nn` option shows PCI vendor and device codes as both numbers and names.

Example outputs of `lspci -nn`:

* For an Ethernet card: 
`03:00.0 Ethernet controller [0200]: Realtek Semiconductor Co., Ltd. RTL8111/8168B PCI Express Gigabit Ethernet controller [10ec:8168] (rev 06)`

    - Here `10ec` is the vendor and `8168` is the product ID
    - `RTL8111/8168B` means chip codes "RTL8111" and "RTL8168B"

* For a graphics card: 
`04:00.0 VGA compatible controller [0300]: Advanced Micro Devices [AMD] nee ATI RV710 [Radeon HD 4350] [1002:954f]`

    - Here `1002` is the vendor and `954f` is the product ID
    - `RV710` is the chip code name
  
Searching on the internet with the vendor/product ID, "Linux" and "driver" as the search terms often
results in information regarding the driver support status for a certain chipset. If a search for
the vendor/product ID does not yield usable results, a search for the chip code names can help.

### Example

This command gives a long output

```Console

$ lspci -nn
# ...
00:14.2 RAM memory [0500]: Intel Corporation Comet Lake PCH Shared SRAM [8086:06ef]
00:14.3 Network controller [0280]: Intel Corporation Comet Lake PCH CNVi WiFi [8086:06f0]
# etc

```

This command allows to search for specific terms (case sensitive)

```Console

$ lspci -nn | grep Network
00:14.3 Network controller [0280]: Intel Corporation Comet Lake PCH CNVi WiFi [8086:06f0]

```

This command shows only devices with specified vendor, device, class ID, and programming interface.

```Console

# The argument syntax for the -d flag is as follows
# - d [<vendor>]:[<device>][:<class>[:<prog-if>]]

# The ID's are given in hexadecimal and may be omitted or given as "*", both meaning "any value".
# The class ID can contain "x" characters which stand for "any digit".

$ lspci -nn -d 8086: # (i)
$ lspci -nn -d :06f0 # (ii)

# (i): will show everything that has 8086 vendor, which in this case is everything
# (ii): will show the 06f0 device/product

```
