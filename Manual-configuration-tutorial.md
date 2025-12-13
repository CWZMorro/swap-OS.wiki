# Multiple OS Hibernation Loop: Manual Setup Guide
This guide documents how to manually configure a seamless loop between multiple operating systems on a UEFI system. This allows you to pause your session in one OS and reboot directly into another, then return later exactly where you left off.

### Prerequisites
- Firmware: UEFI System (Legacy BIOS is not supported).

- Storage: Sufficient disk space on each Linux OS for a Swapfile/Partition (size ≥ 

- Bootloader: Systemd-boot or 

- Permissions: Root/sudo access on all Linux systems; Administrator access on Windows.

## Phase 1: Configure Linux (Repeat for EACH Linux Distro)

If you are dual-booting two Linux distros (e.g., Arch and NixOS), perform these steps on BOTH.

### Step 1: Create a Swapfile

Skip if you already have a swap partition.
#### 1. Create the file (Example for 32GB RAM):
```
sudo dd if=/dev/zero of=/swapfile bs=1M count=32768 status=progress
```
#### 2. Set permissions (Critical for security)
```
sudo chmod 600 /swapfile
```
#### 3. Format as swap & activate it
```
sudo mkswap /swapfile
sudo swapon /swapfile
```

#### Make it Persistent:

Add the following line to /etc/fstab:

(anywhere will do but I put it at the lowest line)

```
/swapfile none swap defaults 0 0
```

You can test it by using systemctl hibernate. If your PC turns off, and when you turn it back on, your windows are still open, then it worked.



### Step 2: Configure Bootloader (Kernel Parameters)

Linux needs to know where to find the saved session on boot.

#### 1. Find your UUID and Offset: 
Run these commands to get the necessary numbers:
```
# Get Partition UUID
findmnt -no UUID -T /swapfile

# Get File Offset
sudo filefrag -v /swapfile | awk 'NR==4 {print $4}' | tr -d .
```
Take note of the output (e.g., `UUID=a1b2...`, `Offset=34816`)
#### 2. Edit Boot Config:
- Systemd-boot: Edit `/boot/loader/entries/arch.conf`. Add to the `options` line: `options ... resume=UUID=YOUR_UUID resume_offset=YOUR_OFFSET`
- GRUB: E`dit /etc/default/grub`. Add to `GRUB_CMDLINE_LINUX_DEFAULT`: `resume=UUID=YOUR_UUID resume_offset=YOUR_OFFSET` Then update grub (`sudo update-grub` or `grub-mkconfig...`).

### Step 3: Configure Initramfs (Arch Linux)

For other distros like Fedora/Debian, this might be automatic or require dracut/initramfs-tools edits.

1. `Edit /etc/mkinitcpio.conf`

2. Add the `resume` hook after `filesystems`: `HOOKS=(base udev ... block filesystems resume fsck)`

3. Regenerate the image:
```
sudo mkinitcpio -P
```
### Verification: 
Run `systemctl hibernate`. If the PC turns off and resumes correctly when you turn it back on, this phase is done.

## Phase 2: The Swap Script

This script lists all UEFI boot entries and lets you choose where to go.
### Step 1. Create the Script
Create a file at `/usr/local/bin/swapos` (or any name you want) with the following content:
```
#!/bin/bash
# swapos - Multi-OS Hibernate Switcher

# --- 1. CHECKS ---
if [[ $EUID -ne 0 ]]; then
  echo "Error: Run as root (sudo swapos)"
  exit 1
fi

# Dependency Check
for cmd in efibootmgr systemctl findmnt grep; do
  if ! command -v $cmd &>/dev/null; then
    echo "Error: Required command '$cmd' is not installed."
    exit 1
  fi
done

# --- 2. OS SELECTION ---
echo "--- Available Boot Entries ---"
# Display boot entries nicely
efibootmgr | grep -E "^Boot[0-9]{4}" | sed 's/\*//'

echo ""
read -p "Enter Boot Number (e.g. 0002) or Name (e.g. Windows): " USER_INPUT

if [ -z "$USER_INPUT" ]; then
  echo "Error: No input provided."
  exit 1
fi

# Find the Hex ID
if [[ "$USER_INPUT" =~ ^[0-9A-Fa-f]{4}$ ]]; then
  TARGET_ID="$USER_INPUT"
else
  TARGET_ID=$(efibootmgr | grep -i "$USER_INPUT" | grep -oP 'Boot\K[0-9A-F]+' | head -n 1)
fi

if [ -z "$TARGET_ID" ]; then
  echo "Error: Boot ID not found for '$USER_INPUT'."
  exit 1
fi

echo "Target Detected: ID $TARGET_ID"

# --- 3. FILESYSTEM SAFETY (CRITICAL) ---
echo "Checking for risky mounts..."

# List of filesystems to unmount (Windows + Shared Linux Data)
FS_TYPES="fuseblk,ntfs,ntfs3,ext4,btrfs,xfs,vfat,exfat"

# Find mounted partitions EXCLUDING system paths (/, /home, /boot, etc.)
# NOTE: We exclude /home so the script doesn't crash itself. 
# WARNING: Do not mount the OTHER Linux's home partition while running this!
MOUNTED_TARGETS=$(findmnt -rn -o TARGET -t "$FS_TYPES" | grep -vE '^/($|boot|efi|dev|proc|sys|run|tmp|var|home|usr|opt|srv)')

if [ -n "$MOUNTED_TARGETS" ]; then
  echo "Unmounting shared drives to prevent corruption..."
  IFS=$'\n'
  for mount_point in $MOUNTED_TARGETS; do
    umount "$mount_point"
    if [ $? -eq 0 ]; then
      echo "✓ Unmounted $mount_point"
    else
      echo "Error: Could not unmount $mount_point. Close apps and try again."
      unset IFS
      exit 1
    fi
  done
  unset IFS
fi

# --- 4. EXECUTION ---
echo "Setting next boot to ID $TARGET_ID..."
efibootmgr --bootnext "$TARGET_ID" &>/dev/null

if [ $? -ne 0 ]; then
  echo "Error: Failed to set boot flag."
  exit 1
fi

echo "Success. Hibernating..."
sleep 1
systemctl hibernate

# --- 5. RECOVERY ---
# This runs if hibernation fails OR when you eventually wake up back in Linux
HIBERNATE_EXIT=$?

if [ $HIBERNATE_EXIT -ne 0 ]; then
  echo "Hibernate failed! Canceling boot switch..."
  efibootmgr -N &>/dev/null
  exit 1
else
  echo "Welcome back to Linux."
fi
```
### Step 2. Make it executable
```
sudo chmod +x /usr/local/bin/swapos
```


## Phase 3: Windows Configuration
1. Boot into Windows. (Tips: you can just use swapos and make sure it works)

2. Open Control Panel -> Hardware and Sound -> Power Options

3. Click "Choose what the power buttons do"

4. Click "Change settings that are currently unavailable" (Shield Icon)

5. UNCHECK "Turn on fast startup"

6. CHECK "Hibernate" (Enables hibernate option in start)

7. Save changes.



