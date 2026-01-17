# Software Dependencies for Behaviour Replication

Below is a list of software that is directly used on the server, along with their use reasons. 
Note that the below chart does not include `lib*` packages, for readability purposes. 
The `apt` package manager should install all required libraries based on the below-listed packages, but note that some libraries may need to be manually installed.

| Package Name | Use case |
| --- | --- |
| `amd64-microcode` | Processor-level firmware updates | 
| `apcupsd` | APC Uninterruptible Power Supply daemon; monitor power usage and safe shutdown |
| `apt-listchanges` | Notify when updating of major changes in packages |
| `apt-listbugs` | Notify when packages have potential bugs |
| `btop` | TUI resource monitor |
| `btrfs-progs` | BTRFS (server root file system) Management utilities |
| `cockpit` | Web management console |
| `docker-ce` | Docker Community Edition |
| `docker-compose-plugin` | Support for Docker Compose | 
| `firmware-linux-free` | self-explanatory |
| `firmware-linux-nonfree` | self-explanatory |
| `firmware-misc-nonfree` | self-explanatory |
| `git` | self-explanatory | 
| `handbrake` | Manual transcoding request; used with X11-Forwarding SSH session for GUI |
| `intel-gpu-tools` | self-explanatory |
| `intel-media-va-driver-non-free` | self-explanatory |
| `lynx` | Terminal web browser | 
| `man-db` | Database of `manpages` |
| `manpages` | Manual pages for installed packages | 
| `mesa-vdpau-drivers` | Additional generic video card drivers |
| `mesa-vulkan-drivers` | Additional generic video card drivers |
| `ncdu` | TUI disk usage analyzer |
| `nfs-kernel-server` | Network File Server |
| `nmap` | Network mapping utilities; useful for port probing and determining if a given hostname is available |
| `nvme-cli` | NVMe drive firmware interface; similar to `smartmontools` |
| `rsync` | Linux terminal file transfer protocol |
| `samba` | Samba/Windows File Share server |
| `smbclient` | Samba/Windows File Share client |
| `tailscale` | Mesh VPN for remote access |
| `tmux` | Terminal multiplexing; useful for starting commands that will continue to run after the SSH session has detached or closed |
| `tree` | Terminal visualiser of directory tree |
| `zfs-dkms` | ZFS Dynamic Kernel Module Support |
| `zfsutils-linux` | Utilities for managing ZFS file systems |

