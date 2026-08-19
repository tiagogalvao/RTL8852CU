# rtl8852cu (`8852cu.ko`) :rocket:

### Original Creator: @morrownr

* https://github.com/morrownr
* https://github.com/morrownr/rtl8852cu-20251113
* https://github.com/morrownr/USB-WiFi

## Linux Driver for USB WiFi Adapters Based on the RTL8832CU and RTL8852CU Chipsets

<i>Author's comments: </i>
* **v1.19.22-103 (Realtek)** (20251113), plus updates from the Linux community
* Realtek development of this driver is ongoing.

<i>My comments: </i>
* Reduced logging
* Better 6GHz support
* No kernel panics (for me at least)
* Monitor mode
* NO support for older kernels (< v6)
* AI Slop

---

## WTF is this?

Long story short:

* Got one of these
* No monitor mode
* Some kernel panics

#### Poked around and found out:

* 6 GHz issues
* A bunch of dead/old kernel code
* Room for improvements
* Full writeup: [Bug Patterns Playbook](docs/Bug_Patterns_Playbook.md)

#### Noticed personal skill issues

* Launch Claude
* *"Good day, Claude! Fix everything, no mistakes."*
* This is the result

---

## DISCLAIMER

**USE AT YOUR OWN RISK**

I am currently using it with Arch Linux and my new toy.\
Things are working.\
Please share, comment and subscribe.




---
