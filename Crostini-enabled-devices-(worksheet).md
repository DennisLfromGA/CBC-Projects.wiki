## Help keep this list updated

Currently, the [official documentation](https://chromium.googlesource.com/chromiumos/docs/+/master/containers_and_vms.md#Supported-Now) lists Crostini support for those devices listed below. However, Crostini is known to work on additional devices thanks to discoveries made by /r/Crostini users. 

Because of this, **the below list is reactionary** and crowdsourced based on individual discoveries, new announcements,  and/or code commits being made. **New devices may be supported but not yet reflected on this page** especially if a [new release was recently published](https://chromereleases.googleblog.com/search/label/Chrome%20OS). With all that in mind, **if you are reading this and the below list is inaccurate, please take the time to edit and update this page, [this topic](https://www.reddit.com/r/Crostini/comments/9e4f0l/crostini_supported_device_list_updated_please/),  or let the mods know**.

As of Sept. 18, 2018, Crostini is available in version M69 in the Stable Channel *on all of the devices below unless otherwise stated*.   
   
You can always follow the getting started guide and see if your device will allow you to enable Crostini since you very well could be the first person to try it out.   

If you're unsure what your device codename is you can find it on the first few lines when you navigate to: `chrome://version`.  It should also be listed on the '[Developer Information for Chrome OS Devices](https://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices#goog-ws-list-table)' along with your Chromebook's system board, CPU, and Kernel version. 

-----
## Known Working Devices   
(Boardnames shown as 'Supported Now' on [official documentation](https://chromium.googlesource.com/chromiumos/docs/+/master/containers_and_vms.md#Supported-Now)).   

Codename/Boardname  |Brand |Model Name
:---|:---|:---
Akali / Akali360 |Acer|[Spin 13 (CP713-1WN-53NF)](https://www.acer.com/ac/en/US/content/professional-series/acerchromebookspin13)
banon|Acer| Chromebook 15 (CB3-532) **\[beta channel\]**
bob|ASUS| Chromebook Flip C101PA
coral|Acer| Chromebook 11 (C732, C732T, C732L & C732LT )
 | | Chromebook 11 (CB311 - 8H / 8HT)
 | | Chromebook 15 CB315-1H / 1HT
 | | Chromebook Spin 15 CP315-1H / 1HT
 | | Chromebook Spin 11 (CP311-1H & CP311-1HN)
 |CTL | Chromebook J41 / J41T
 | | chromebook NL7
 | | chromebook NL7T-360
 | Lenovo | 100e Chromebook
celes|Samsung |Chromebook 3 (XE500C13) \[beta channel\]
cyan|Acer |Chromebook R11 (CB5-132T / C738T / CB3-132)
edgar|Acer |Chromebook 14 (CB3-431)
elm|Acer | Chromebook R13 (CB5-312T) **\[dev channel M72\]**
eve|Google | Pixelbook
fizz|Acer | Chromebox CXI3 
 | ASUS |Chromebox 3, 
 | CTL |Chromebox CBx1|
 | HP |Chromebox G2, 
 | ViewSonic |NMP660 Chromebox, 
kevin|Samsung | Chromebook Plus
vayne/nami|Dell |Inspiron 14 7486
 | Lenovo | Yoga C630
nautilus|Samsung |Chromebook Plus (V2)
pyro|Lenovo |Thinkpad 11e Chromebook (4th Gen)
 | | Lenovo Thinkpad Yoga 11e Chromebook (4th Gen)
robo360/coral|Lenovo |500e
reef|ASUS |Chromebook C213NA, 
 | Acer| Chromebook Spin 11 (R751T / CP511)
sand|Acer | Chromebook 15 (CB515-1HT/1H)
scarlet|Acer |Chromebook Tab 10 (D651N / D650N)
snappy|HP |Chromebook 11 G6 EE, 
 | | Chromebook 14 G5, 
 | | Chromebook x360 11 G1 EE
 | | Chromebook x360 11-ae131nr **\[beta channel\]**
setzer|HP |Chromebook 11 G5 **\[beta channel\]**
soraka|HP |Chromebook x2

--------
## Expected to get Crostini soon
The following list of devices is expected to receive Crostini soon based on recent code commits ([source](https://www.xda-developers.com/apollo-lake-chromebooks-acer-asus-lenovo-dell-linux-app/)).  
 
Codename/Boardname  |Brand |Model Name
:---|:---|:---
nasher/coral|Dell | Chromebook 11 5190
nasher 360/coral|Dell |Chromebook 11 2-in-1 5190
-----
## Unsupported Devices According to Google
Device Description  |Reason
:---|:---
Any device with BayTrail.|No VT-x.
Any device with Linux kernel 3.14 or older.|Requires backports.
Any device with a 32-bit ARM CPU.|Firmware issues, limited storage/RAM.

## [Devices That Will Never Get Crostini](https://www.reddit.com/r/Crostini/wiki/faq/devices-that-will-never-get-crostini)
[Full list here](https://www.reddit.com/r/Crostini/wiki/faq/devices-that-will-never-get-crostini)