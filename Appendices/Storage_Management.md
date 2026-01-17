# Storage Management

## SATA, SAS, and NVMe: Hardware Storage Management

Physical storage drives are separated into several categories. 
Firstly, they can be separated between Solid State Drive (SSD) and Hard Disk Drives (HDD; also commonly referred to coloquially as "spinning rust").
SSDs are significantly faster than HDDs in both read and write speeds, regularly orders of magnitude faster. 
This is contrasted by HDDs being lower cost-per-terabyte than SSDs.

Secondly, they can be separated into the physical form factor. 
Hard drives typically come in 2.5" width and 3.5" width standard sizes. 
While 2.5" drives are available, they are not recommended, as they are not as data-dense as 3.5" drives. 
2.5" HDDs were originally used primarily in laptops, and have since been superceded by low-cost SSD drives.
These do still have use-cases, however for long-term storage 3.5" hard drives are anecdotally better for stability and reliability.
Consumer SSDs, by contrast, come in 2.5" and M.2 form factors.
Enterprise SSDs also come in 3.5" varieties, however they are cost-prohibitive for consumer and pro-sumer use-cases.
2.5" SSDs are generally slower than M.2 SSDs, but as will be discussed in a moment, this is not always the case.
M.2 SSDs have 3 major physical interfaces, B-key, M-key, and B+M-key. 
M.2 SSDs also come in several dimensions; 2230 (22mm x 30mm), 2242 (22mm x 42mm), 2280 (22mm x 80mm), and 22110 (22mm x 110mm) are the most common, with 2280 being by far the most prevalent. 
M.2 SSDs are almost always mounted directly onto the motherboard of a given computer.


Thirdly, they can be categorised into the communication standard with which they talk with the computer.
Hard drives come in either SATA or SAS communication standards. 
SATA is the consumer-spec communication standard, while SAS is the server-grade standard.
SAS drives can communicate faster than SATA drives, but are more expensive than SATA drives.
Consumer SSDs come in SATA and NVMe. 
SAS SSDs exist, although they are very hard to find.
All 2.5" SSDs use the SATA communication standard. 
M.2 SSDs can come in either SATA or NVMe. 
Some sources claim that the keying of an M.2 SSD can determine the communication standard, however keys have overlap in their supported communication standards.
The best way to determine the communication standard of a given drive is to either look at it's datasheet or it's printed sticker.
The only way to consistently determine the supported communication standards of the sockets on motherboards for M.2 SSDs is to consult the manual.

`snowglobe` uses SATA HDDs, SATA 2.5" SSDs, SATA M.2 SSDs, and NVMe M.2 SSDs.
As the motherboard has a limited number of SATA ports, an add-in Host Bus Adapter (HBA) card is used.
This card supports both SATA and SAS drives, however only SATA cables are used. 

### Aside: RAID and HBA cards

HBA cards are commonly confused for RAID cards, ***they are very different***.
HBA cards directly expose individual devices transparently to the host device (the computer it is attached to), while RAID cards expose all drives as a single disk.

RAID stands for "Redundant Array of Inexpensive Disks", and is designed to allow multiple storage devices to contain information, such that if one storage device fails, the information is still accessible.
RAID comes in three varieties; Hardware, Software, and Firmware.

Hardware RAID cards are somewhat volatile and prone to data loss; further discussions on RAID controllers can be found on [the Level1Techs forum](https://forum.level1techs.com/t/hardware-raid-is-dead-and-is-a-bad-idea-in-2022-questions/183849), on reddit, and many other locations.
Parity calculations are done on a specialised IC on the card, meaning that if the RAID card itself fails, all data on the array is lost, ***even if you purchase a replacement card***.
Firmware RAID is done through the motherboard BIOS, and presents many of the same problems as Hardware RAID; it is functionally the same thing, but without the add-in card.
Software RAID removes this barrier, while restricting the option of operating systems capable of accessing the drives.
There are many solutions, however the solution used by this document is ZFS, as it has some of the clearest documentation, the longest lifetime, and wide support across Linux distributions.

## ZFS: Exposing Hardware to the OS

Hard drives are allocated in software into `vdev`s, which are then allocated as pools, which are then mounted as unique directories.
Currently, each `vdev` contains 3 drives, and said `vdev`s are configured as RAIDZ1.
This means that each `vdev` can lose a singular drive and regenerate the data lost. 
This pool is then mounted using a mountpoint as described in Oracle's documentation.

Previously, pools were supported with a cache drive.
However, this has since been dropped in favour of an expanded cache.
For more information on ZFS management, please see [Oracle's documentation](https://web.archive.org/web/20250815064955/https://docs.oracle.com/cd/E19253-01/819-5461/index.html), particularly the chapter on [ZFS storage pool management](https://web.archive.org/web/20200815180704mp_/https://docs.oracle.com/cd/E19253-01/819-5461/gavwn/index.html).
Klara Systems also has a [variety of information](https://klarasystems.com/zfs-basecamp/) on ZFS for more accessible, readable, and opinionated content on the matter.

## NFS and Samba: Exposing Storage to the Network

`snowglobe`, on occasion, will allow portions of storage to be exposed over the network to other computers, primarily for backups and recovery.
This is done through NFS and Samba, depending on the target system. 

### Samba

A brief description of Samba management is described on the [Debian wiki](https://wiki.debian.org/Samba/ServerSimple). 

In short, Samba shares are managed in `/etc/samba/smb.conf`. 
Each share is a unique header, with a unique path, as well as local-file-system permissions. 
Users connecting are required to have a local account, and a password assigned in Samba.
***This password can be different from the password of the local account.***

### NFS

A simple NFS setup is described on the [Debian wiki](https://wiki.debian.org/NFSServerSetup).

In short, NFS shares are declared in `/etc/exports`, and then mounted on the client computer via CLI argument or GUI, or configured in `/etc/fstab` for permanent mounting at boot-time.

Note that NFS doesn't natively have a secure mechanism for communicating, and NFSv3 directly exposes inodes to the end user. NFSv4 allows for authentication through Kerberos, but [this can be difficult to set up itself](https://blogsystem5.substack.com/p/demystifying-secure-nfs).
