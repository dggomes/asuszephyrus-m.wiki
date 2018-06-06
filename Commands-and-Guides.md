**Preparation:**
Disable VT-D on Advanced BIOS config
Get installation USB ready with Unibeast with the High Sierra file downloaded from App Store
Create a HFS+ partition with MacDrive http://www.mediafour.com/software/macdrive/

**Installation**
Restart and press ESC during boot to select the bootable USB
Install MacOS in the HFS+ partition
During the installation the computer will restart a few times, always load the new HFS+ partition so the installation can continue (not the USB)

**General commands**
Mount EFI partition: 
- diskutil list
- diskutil mount /dev/disk*s*
*to be replaced by disk info

Dump DSDT and SSDT files: Press F4 when Clover is loaded; before selecting the Hard-Disk to boot.

Disassemble DSDT and SSDT files: iasl -da -dl *.aml