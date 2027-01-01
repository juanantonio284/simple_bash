# Installing Debian - Part 1: Theory

This is a cut, pasted, chopped-up, and commented summary of the Debian GNU/Linux Installation Guide
from September 7, 2025 (Trixie). If you want fidelity to the original, this is not the place!

**Dec 27, 2026**

[This document][inst-guide_amd64_html] contains installation instructions for the Debian GNU/Linux
13 system (codename "trixie"), for the 64-bit PC ("amd64") architecture. It also contains pointers
to more information and information on how to make the most of your new Debian system. 

To obtain and install Debian, see the [installation information][inst_info] page and
the [Installation Guide][inst_manual_landing_page]. 

## What is a "CD image" anyway?

[source][cd_image]

[cd_image]: https://www.debian.org/CD/faq/#what-is

A CD image is the exact representation of the data on a CD in a normal computer file ... In Debian,
we use the term CD image as a common way to describe a range of things, many of which don't even
fit on CD! The name is old, but it has stuck. We regularly build multiple different types of
image:

* Debian installer images in multiple sizes. These range from small CD-sized netinst images for
  quick download up to large complete sets of images designed for DVD, Blu-Ray (BD) or Dual-Layer
  Blu-Ray (DLBD) media.

* Debian live images - live systems designed to be run directly from USB/CD/DVD without needing
  installation. 

In many cases, these installer and live images can often be written directly to USB flash drives
with no CD involved; don't be put off by the name CD image!

For a correctly written image, the .iso file must not appear on the media when you access it!
Instead, you should see a number of files and directories (in the case of a Debian installer image,
this includes a dists directory and a README.html file).

The .iso format we use for our images is roughly comparable to a .zip file: It contains other files
and directories, and only these will appear on the final USB/CD/DVD medium. Some archive programs
allow you to unpack .iso files. Do not use this feature to create a USB/CD/DVD from the unpacked
files! The resulting medium will fail to boot because the .iso format includes special information
related to booting from the USB/CD/DVD, which is lost when you unpack the file. 

See below on how to correctly write a CD/DVD image under Linux, Windows or Mac OS, or how to write
an image to a USB flash drive.

<!-- How to record a CD in linux -->
<!-- https://www.debian.org/CD/faq/#record-unix -->

<!-- How do I write a USB/CD/DVD/BD image to a USB flash drive under Linux? -->
<!-- https://www.debian.org/CD/faq/#write-usb -->
<!-- The instructions in the link above aren't great, better to see the text below. But the link -->
<!-- is kept because in introduces the dd command which might be good to study later. -->

## Steps for installing Debian GNU/Linux

[From Page 3, Chapter 1, *Welcome to Debian*]

1. Determine whether your hardware meets the requirements for using the installation system
    * We recommend at least 512MB of memory and 4GB of hard disk space to perform an installation.

2. Backup your system, plan ahead ...

3. Obtain System Installation Media, the necessary installation files for your method of
installation.

4. Boot into the installation system.

<!-- look at this -->
5. Perform the actual installation according to *Chapter 6, Using the Debian Installer*. This
involves:
    * choosing your language
    * configuring peripheral driver modules
    * configuring your network connection so that remaining installation files can be obtained
      directly from a Debian server (if you are not installing from a set of DVD installation
      images)
    * partitioning your hard drives and installation of a base system[^note_partition]
    * then selection and installation of tasks

6. Boot into your newly installed base system

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->
## Devices Requiring Firmware

[From Page 7, Chapter 2, *System Requirements*]

[Note: This seems very important. Almost certainly, you will have to solve firmware problems.]

Besides the availability of a device driver, some hardware also requires so-called *firmware*
or *microcode* to be loaded into the device before it can become operational. This is most common
for network interface cards (especially wireless NICs), but for example some USB devices and even
some hard disk controllers also require firmware.

...

On many older devices which require firmware to work, the firmware file was permanently placed in an
EEPROM/Flash chip on the device itself by the manufacturer. Nowadays most new devices do not have
the firmware embedded this way anymore, so the firmware file must be uploaded into the device by
the host operating system every time the system boots.

In most cases firmware is non-free according to the criteria used by the Debian GNU/Linux project
and thus cannot be included in the main distribution[^note_firmware]. 

... official installation images can include non-free firmware packages. By default, 
debian-installer will detect required firmware (based on kernel logs and modalias information), and
install the relevant packages if they are found on an installation medium (e.g. on the netinst).
The package manager gets automatically configured with the matching components so that those
packages get security updates. This usually means that the non-free-firmware component gets
enabled, in addition to main.

```
Notes regarding passages below: 
* Not sure why someone would want to and, more importantly, not sure what the recommendation is or
  what exactly they're trying to say in this context
* Loading the firmware from a USB stick might be important, keep in mind
```

Users who wish to disable firmware lookup entirely can do so by setting the `firmware=never boot`
parameter. It's an alias for the longer `hw-detect/ firmware-lookup=never` form.

Unless firmware lookup is disabled entirely, `debian-installer` still supports loading firmware
files or packages containing firmware from a removable medium, such as a USB stick. See *Section
6.4, Loading Missing Firmware* for detailed information on how to load firmware files or packages
during the installation. Note that debian-installer is less likely to prompt for firmware files now
that non-free firmware packages can be included on installation images.

If the debian-installer prompts for a firmware file and you do not have this firmware file available
or do not want to install a non-free firmware file on your system, you can try to proceed without
loading the firmware. There are several cases where a driver prompts for additional firmware
because it may be needed under certain circumstances, but the device does work without it on most
systems (this e.g. happens with certain network cards using the tg3 driver).

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->
## Overview of Installation Media

[From Page 8, Chapter 2, *System Requirements*]

This section will help you determine which different media types you can use to install Debian.
There is a whole chapter devoted to media, Chapter 4, Obtaining System Installation Media, which
lists the advantages and disadvantages of each media type. You may want to refer back to this page
once you reach that section.

[Why would I refer back to a short introductory part when I'm in the detailed chapter?]

* USB Memory Stick: Most modern computer systems also allow booting the debian-installer from such a
  stick. Booting from USB media is the standard way of installing a new operating system on many
  modern computer systems.

* Network: The network can be used during the installation to retrieve files needed for the
  installation. Whether the network is used or not depends on the installation method you choose
  and your answers to certain questions that will be asked during the installation. 
  
  [Maybe, I should have taken this to mean "connect computer to ethernet because the wifi might not
  be working and it will make things easier ..."]

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->
## Overview of the Installation Process

[From Page 10, Chapter 3, *Before Installing Debian GNU/Linux*]

First, just a note about re-installations. With Debian, a circumstance that will require a complete
re-installation of your system is very rare... much effort has been put into avoiding the need for
re-installation, so think of it as your very last option. The installer is not designed to
re-install over an existing system.

Here's a road map for the steps you will take during the installation process.

1. Back up any existing data or documents on the hard disk where you plan to install.

2. Gather information about your computer and any needed documentation, before starting the
installation.

3. Locate and/or download the installer software and any specialized driver or firmware files your
machine requires.
    * [This seems really important but ...]

4. Set up boot media such as CDs/DVDs/USB sticks or provide a network boot infrastructure from which
the installer can be booted.
    * [i.e. prepare the USB stick]

5. Boot the installation system.
    * [i.e. boot computer from USB stick (press `alt/option` key on a mac as soon as you power it)]

6. Select the installation language.

7. **Activate the ethernet network connection, if available.**

8. If necessary, resize existing partitions on your target harddisk to make space for the
installation.

9. Create and mount the partitions on which Debian will be installed.

10. Watch the automatic download/install/setup of the base system.

11. Select and install additional software.
    * [I'm not clear on whether this happened]

12. Install a boot loader which can start up Debian GNU/Linux and/or your existing system.
    * [What?]

13. Load the newly installed system for the first time.

**Packages involved in installation**

[From Page 11, Chapter 3, *Before Installing Debian GNU/Linux*]

The installer software, `debian-installer`, is the primary concern of this manual. It detects
hardware and loads appropriate drivers. Many more actors play smaller parts in this process, but
debian-installer has completed its task when you load the new system for the first time.

`debian-installer` uses: 

* `dhcp-client` to set up the network connection
* `debootstrap` to install the base system packages
* `tasksel` to allow you to install certain additional software
    - To tune the system to your needs, tasksel allows you to choose to install various predefined
      bundles of software like a Web server or a Desktop environment.

```
Notes regarding passage below: 
* Not sure this was given as an "option"
* It's not obvious how "the X Window System is completely separate from debian-installer, and in
  fact is much more complicated". It seems like the graphical part (gnome) was part of the regular
  installation.
* Keeping the passage below because, although unclear, it alludes to other forms of installing and
  running a system, which might be worth exploring
```

One important option during the installation is whether or not to install a graphical desktop
environment, consisting of the X Window System and one of the available graphical desktop
environments. If you choose not to select the " Desktop environment" task, you will only have a
relatively basic, command line driven system. Installing the Desktop environment task is optional
because in relation to a text-mode-only system it requires a comparatively large amount of disk
space and because many Debian GNU/Linux systems are servers which don't really have any need for a
graphical user interface to do their job. Just be aware that the X Window System is completely
separate from debian-installer, and in fact is much more complicated. Troubleshooting of the X
Window System is not within the scope of this manual.

<!-- still page 11 -->

[This website][debian_hardware_support] often contains useful information on configuring or using
your hardware.

### Finding Sources of Hardware Information

[From Page 11, Chapter 3, *Before Installing Debian GNU/Linux*]

In many cases, the installer will be able to automatically detect your hardware. But,
still, **familiarize yourself with your hardware before the install**.

`You should probably do all of the following, especially if you plan on getting rid of the native
Apple OS, it later becomes difficult to get the exact info.`

Hardware information can be gathered from:

* The manuals that come with each piece of hardware.

* The BIOS/UEFI setup screens of your computer. You can view these screens when you start your
  computer by pressing a combination of keys. Check your manual for the combination. Often, it is
  the Delete or the F2 key, but some manufacturers use other keys or key combinations. Usually upon
  starting the computer there will be a message stating which key to press to enter the setup
  screen.

* System commands or tools in another operating system, including file manager displays. This source
  is especially useful for information about RAM and hard drive memory.

* Etc. 

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->

This other website ...

https://wiki.debian.org/InstallingDebianOn/Apple

* All Apple phone and tablets use the ARM architecture and from 2021 Apple switched to ARM for all
  their computers.

* All Apple (non-phone) computers released between 2006 and 2020 run on Intel processors, and boot
  using EFI (a successor to the earlier BIOS).

* Older Apple computers (1998–2005) run on PowerPC processors, and boot using OpenFirmware.

* Even older Apple computers (pre-1998 Macs) run on Motorola 68000 (m68k) processors.

Most pages refer to older (Intel-based) models. Installing Debian on current arm64 models requires
packages not distributed in the Debian archive. Powerpc is a supported architecture. m68k has not
been supported since etch (2007), but packages still exist in unstable.

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->
# Hardware Compatibility
[From Page 12, Chapter 3, *Before Installing Debian GNU/Linux*]

Drivers in Linux in most cases are not written for a certain "product" or "brand" from a specific
manufacturer, but for a certain hardware/chipset. Many seemingly different products/brands are
based on the same hardware design; it is not uncommon that chip manufacturers provide
so-called "reference designs" for products based on their chips ... This has advantages and
disadvantages: 

* An advantage is that a driver for one chipset works with lots of different products from different
  manufacturers, as long as their product is based on the same chipset.

* The disadvantage is that it is not always easy to see which actual chipset is used in a certain
  product/brand. Unfortunately sometimes device manufacturers change the hardware base of their
  product without changing the product name or at least the product version number, so that when
  having two items of the same brand/product name bought at different times, they can sometimes be
  based on two different chipsets and therefore use two different drivers or there might be no
  driver at all for one of them.

## Find out which chipset is used

For USB and PCI/PCI-Express/ExpressCard devices, a good way to find out on which chipset they are
based is to look at their device IDs. All USB/PCI/PCI-Express/ExpressCard devices have so
called "vendor" and "product" IDs, and the combination of these two is usually the same for any
product based on the same chipset. On Linux systems, these IDs can be read with: 
  
* the `lsusb` command for USB devices

* the `lspci -nn` command for PCI/PCI-Express/ExpressCard devices

[See separate files for notes on how to use these commands]

<!-- continue here -->
<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->
# Obtaining System Installation Media

By far the easiest way to install Debian GNU/Linux is from a set of official Debian installation
images.

* You can buy a set of CDs/DVDs or an USB stick from a vendor (see the CD vendors page). 
* You may also download the installation images from a Debian mirror and make your own set, if you
  have a fast network connection and a CD/DVD burner. 
* Or the modern way: write such image to an USB stick (see the Debian CD/DVD page and Debian CD FAQ
  for detailed instructions).

Much effort has been expended to ensure the most-used files are on the first DVD image, so that a
basic desktop installation can be done with only the first DVD. Also, keep in mind: if the
installation media you are using don't contain some packages you need, you can always install those
packages afterwards from your running new Debian system (after the installation has finished). If
you need to know on which installation image to find a specific package, visit
https://cdimage-search.debian.org/.

### Preparing Files for USB Memory Stick Booting

To prepare the USB stick, we recommend to use a system where GNU/Linux is already running and where
USB is supported. ... 

* When the USB stick is inserted, it will be mapped to a device named `/dev/sdX`, where the "X" is a
  letter in the range a-z. You should be able to see to which device the USB stick was mapped by
  running the command `lsblk` before and after inserting it. (The output of `dmesg`, as root, is
  another possible method for that.) To write to your stick, you may have to turn off its write
  protection switch.

* After typing `lsblk` in terminal with, usb stick inserted, output was a bunch of stuff including
  the following: 

```
sda           8:0    1  14.6G  0 disk 
├─sda1        8:1    1   200M  0 part 
└─sda2        8:2    1  14.4G  0 part /media/username/name_of_usb_drive
```

* After unmounting (*not* ejecting) drive, the output of `lsblk` was the following

```
sda           8:0    1  14.6G  0 disk 
├─sda1        8:1    1   200M  0 part 
└─sda2        8:2    1  14.4G  0 part 
```

Debian installation images for this architecture are created using the isohybrid technology; that
means they can be written directly to a USB stick, which is a very easy way to make an installation
media. Simply choose an image (such as the netinst or DVD-1) that will fit on your USB stick. See
Section 4.1, "Official Debian GNU/Linux installation images" to get an installation image.

The installation image you choose should be written directly to the USB stick, overwriting its
current contents. **IMPORTANT**: The image must be written to the whole-disk device and not a
partition, e.g. /`de- v/sdb` and not `/dev/sdb1`. **Unmount** the USB stick (not "eject") and write
the image:

```Bash

# 1
# When the USB stick is inserted, it will be mapped to a device named `/dev/sdX`, where the "X" is a
# letter in the range a-z. You should be able to see to which device the USB stick was mapped by
# running the command `lsblk` before and after inserting it. (To write to your stick, you may have
# to turn off its write protection switch).
lsblk

# 2 UNMOUNT USB

# 3
cd path/to/folder/that/contains/image

# 4
sudo cp debian-13.8.0-amd64-DVD-1.iso /dev/sda # (i) .....

# 5
sync                                           # (ii) ....
# Even if a file copy appears finished, data may still be transferring in the background. Running
# sync before unmounting or unplugging a USB drive prevents data corruption.

# (i): This took a very long time with usb stick 1, and a very short time with usb stick 2.
# (ii): This took a very short time with usb stick 2, and a very long time with usb stick 1.
# This difference in times was likely because usb stick 1 was newer and had a different technology

```

Simply writing the installation image to USB like this should work fine for most users. For special
needs there is this wiki page.

### Debian installation media for USB, CD, DVD

<!-- If you simply want to install Debian and have an Internet connection on the target computer we recommend the Network Install media which is a smaller download. -->

On amd64 and arm64 architectures, all USB/CD/DVD images can be used on a USB stick too.

https://www.debian.org/CD/

If you read only one document before installing, read our Installation Howto, a quick walkthrough of
the installation process. 

https://www.debian.org/releases/stable/amd64/apa


<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->

[inst_info]: https://www.debian.org/releases/trixie/debian-installer/

[inst_manual_landing_page]: https://www.debian.org/releases/trixie/installmanual
 
[inst-guide_amd64_html]: https://www.debian.org/releases/stable/amd64/index.en.html

[debian_hardware_support]: https://wiki.debian.org/Hardware?pow_referer=

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->

[^build_version]: build version of this manual: 20250803+deb13u1

[^note_firmware]: But under certain conditions, drivers will be "available as a separate package from the non-free-firmware section of the archive". Not sure what "archive" is (a separate thing or part of the installation image).

[^note_partition]: (Some background about setting up the partitions for your Debian system is explained in *Appendix C, Partitioning for Debian*.)
