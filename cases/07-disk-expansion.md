# 07 · Expanding the Windows 11 system drive

[Back to the lab](../README.md)

**Resolved · December 24, 2026 · DESKTOP-535P71G**

I expanded the Windows 11 virtual disk from 20 GB to 80 GB in VirtualBox, but Windows still showed only 18.84 GB on C:. I traced the problem to the partition layout and extended C: to 79 GB while keeping Windows Recovery enabled.

## Why C: stayed small

I ran `fsutil volume diskfree C:` and found only 156.9 MB free. After disabling hibernation and running Disk Cleanup, I checked again. Free space had fallen to 125.3 MB.

![125.3 MB free on C: after cleanup](../evidence/disk07-free.png)

DiskPart showed three different measurements that explained the problem.

| Check | Result |
|---|---|
| `list disk` | Disk 0 had 80 GB of capacity and 60 GB unallocated. |
| `list volume` | The Windows volume still occupied about 18 GB. |
| `select disk 0` followed by `list partition` | A 973 MB recovery partition followed the Windows partition. |

![DiskPart shows the recovery partition immediately after Windows](../evidence/disk07-layout.png)

VirtualBox had expanded the disk successfully. Windows needed unallocated space immediately after C: to extend it. The recovery partition sat in the way.

## How I moved the recovery partition

I checked `reagentc /info` and confirmed that Windows Recovery used partition 4. I also ran `manage-bde -status C:`. The volume was encrypted and unlocked, with protection off and no key protectors listed. I left the encrypted volume untouched in GParted.

I took a VirtualBox snapshot before changing the partition layout. When a Windows command to restart into firmware returned error 203, I used the VM’s UEFI Boot Manager to start GParted Live from the virtual CD-ROM.

GParted reported that the GPT partition table still reflected the smaller disk. I chose **Fix** to account for the added capacity. The recovery partition was still between Windows and the unused space.

![GParted before moving the 973 MiB partition](../evidence/disk07-before.png)

I then moved the NTFS recovery partition to the end of the disk. Once the operation finished, GParted showed 60.29 GiB of unallocated space directly after the Windows partition.

![60.29 GiB available between Windows and recovery](../evidence/disk07-after.png)

## How I verified the result

Back in Windows, I selected C: in DiskPart and ran `extend`. I checked the volume list and then ran `reagentc /info` again.

| Check | Before | After |
|---|---|---|
| C: capacity | 18.84 GB | 79 GB, Healthy |
| Recovery partition | 973 MB | 972 MB, Healthy |
| Windows Recovery Environment | Enabled on partition 4 | Enabled on partition 4 |

![Windows reports 79 GB on C: and recovery enabled on partition 4](../evidence/disk07-result.png)

I verified the expanded volume and the recovery configuration. I did not test a recovery boot or confirm whether the earlier freezing stopped.

**What I learned.** When a user reports that a disk upgrade made no difference, I check the disk capacity, volume size and partition order separately. Here, the large amount of unallocated space told me the virtual disk expansion had already worked.
