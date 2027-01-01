# Installing Debian - Part 2: Practical

## 0. Install

**Absolutely** read the [theory file][installing_debian_1_theory] before doing this! These steps are
  only a quick and simple summary, assuming all the proper preparation and understanding; probably
  not good to do this straight away.

1. Download the [Debian distribution image][], 
preferably the large DVD version through [BitTorrent][debian_torrent].

2. Write to a USB stick (see more complete explanation in theory file).

```Bash

# 2.1
# When the USB stick is inserted, it will be mapped to a device named `/dev/sdX`, where the "X" is a
# letter in the range a-z. You should be able to see to which device the USB stick was mapped by
# running the command `lsblk` before and after inserting it. (To write to your stick, you may have
# to turn off its write protection switch).
lsblk

# 2.2 UNMOUNT USB

# 2.3
cd path/to/folder/that/contains/image

# 2.4
sudo cp debian-13.8.0-amd64-DVD-1.iso /dev/sda # (i) .....

# 2.5
sync                                           # (ii) ....
# Even if a file copy appears finished, data may still be transferring in the background. Running
# sync before unmounting or unplugging a USB drive prevents data corruption.

# (i): This took a very long time with usb stick 1, and a very short time with usb stick 2.
# (ii): This took a very short time with usb stick 2, and a very long time with usb stick 1.
# This difference in times was likely because usb stick 1 was newer and had a different technology

```

3. Plug in computer to ethernet.

4. Install.

## 1. Basic configuration

1. Add a shortcut for opening the terminal

* The GUI desktop GNOME by default on Debian out of the box will not have any pre-defined keyboard
  shortcut to access a common application like Terminal; [add it yourself][terminal_shortcut]. 

* You might also want to change the color scheme in the terminal to a more traditional green on
  black (or whatever else). The terminal you see is the "gnome-terminal" and you change its
  settings in the graphical interface.  
    - [`Sandwich button`], `Preferences`, `Profiles`, `Unnamed` [or whatever the name of the profile is]
    - `Colors` tab
    - `Built-in schemes:` drop-down menu, `Green on black`

2. Open the sources list text file (i.e. the "`/etc/apt/sources.list`" file) and add sources if [apt is not working][apt_not_working]

3. Install [Sublime Text][sublime_linux]

4. Install Synaptic Package Manager

`sudo apt install synaptic`

5. Install broadcom firmware if your wifi is not working and uses broadcom hardware (apple)

See [this][yt_video_wifi] and [this][ask_ub_install-broadcom]

## 2. Basic daily usage configuration

1. Uninstall Firefox ESR (Extended Support Release) that comes in Debian.

    `sudo apt remove firefox-esr`

2. Install Firefox [from Mozilla using a script that uses apt][firefox_script]. You may also consider doing it [manually][firefox_manual] (you'll probably do what the script would do).

3. Add multimedia codecs and install vlc
https://youtu.be/K72XJHurdUY?t=2191

4. Add backports repository
https://youtu.be/K72XJHurdUY?t=2336

<!-- https://www.learnlinux.tv/debian-12-12/ -->

<!-- Install Google Chrome -->

<!-- Replace Libre Office -->

<!-- gnome-shell-extension-manager ? -->

<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->
<!-- ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈ -->

<!-- ## 0. Install -->

[installing_debian_1_theory]: https://github.com/juanantonio284/simple_bash/blob/f989a1d877f2f854a2287c13f8ce88c7301dd09e/operating_system/installing_debian_1_theory.md

[Debian distribution image]: https://www.debian.org/distrib/

[debian_torrent]: https://www.debian.org/CD/torrent-cd/

<!-- ## 1. Basic configuration -->

[terminal_shortcut]: https://linux.how2shout.com/how-to-add-a-terminal-opening-shortcut-in-debian-linux/

[apt_not_working]: https://www.linuxquestions.org/questions/linux-newbie-8/%5Bhelp%5D-debian-linux-13-2-apt-does-not-work-4175756687/

[sublime_linux]: https://www.sublimetext.com/docs/linux_repositories.html

[yt_video_wifi]: https://www.youtube.com/watch?v=npDaYOgpDaA

[ask_ub_install-broadcom]: https://askubuntu.com/questions/55868/installing-broadcom-wireless-drivers

<!-- SOS -->

[firefox_script]: https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions

[firefox_manual]: https://support.mozilla.org/en-US/kb/manually-install-firefox-linux
