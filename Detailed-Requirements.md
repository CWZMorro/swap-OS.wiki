# Detailed Requirements
## System & Firmware Requirements

1. UEFI Firmware: The tool relies exclusively on efibootmgr to manipulate EFI variables (specifically the BootNext flag) to switch operating systems. Legacy BIOS (CSM) is not supported.

2. Root Privileges: The application must be run as root (e.g., via sudo). It requires permission to modify system power states (systemctl hibernate) and write to EFI variables.

## Kernel & Bootloader Configuration

1. Kernel Hibernation Support: The Linux kernel must be compiled with hibernation support. The script verifies this by checking for the existence of the string "disk" in `/sys/power/state`.

2. Active Swap Space: A swap file or swap partition must be active and sufficiently large to store the system's RAM contents.

3. Kernel Resume Parameter: The bootloader (GRUB, systemd-boot, etc.) must pass the `resume` argument to the kernel.

   - Requirement: The script explicitly searches `/proc/cmdline` for the string `resume=`

   - Format: Typically `resume=UUID=<swap_device_uuid>`

   - Initramfs Hooks: While not checked by the script directly, the error message advises ensuring "resume hooks" are configured in initramfs generator (e.g., mkinitcpio, dracut) to process the resume parameter during boot.

## Software Dependencies

The following utilities must be installed and accessible in the system $PATH:

- Systemd: The script uses `systemctl hibernate` to trigger the suspend-to-disk process. It is incompatible with other init systems without modification.

- efibootmgr: Required to list available boot entries and set the BootNext variable for the subsequent reboot.

- util-linux:

  - findmnt: Used to detect mounted shared partitions (NTFS, exFAT, etc.) that need to be safely unmounted.

  - umount: Used to unmount those partitions to prevent data corruption.

- Grep: Must support Perl-compatible regular expressions, as the script uses `grep -oP` to parse boot IDs.

- Bash: The script interprets input and logic using standard Bash syntax.

- Sed: Used for text stream editing to format boot entry lists.

### Operational Constraints

- Shared Partitions: The user must be willing to have shared data partitions unmounted. The script automatically detects and attempts to unmount partitions formatted with: fuseblk, ntfs, ntfs3, ext4, btrfs, xfs, vfat, and exfat (excluding system directories).

Note: If these cannot be unmounted (e.g., files are in use), the script will abort execution to protect filesystem integrity.