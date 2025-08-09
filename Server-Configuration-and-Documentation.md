# Basic Structure and Common Terms

The following definitions and clarifications will make understanding the rest of this document much easier.

Firstly, for my own pedantry: all discussed systems will fall into 2 categories; Windows and Linux. There are other extant platforms in the services being used, such as MacOS and FreeBSD, and these have several behaviours which are unique to either platform. However, the majority of these changes are sufficiently abstracted away from the user so that both MacOS and FreeBSD can be classified under the "Linux" moniker. When differences between any of these platforms are significant to a user and/or administrator, they will be denoted.

- `snowglobe`: The primary server where services are hosted. 
- `permafrost`: Offsite storage backup.
- ZFS: Zed File System; this is the backbone of the storage management system used by `snowglobe`. This manages drive redundancy, so-called "snapshots", and efficient data replication to `permafrost`
- Docker: Containerisation platform used to isolate services and software running on `snowglobe`
- Docker Compose: YAML-based system for managing multiple Docker containers
- NFS: Network File System; similar to Samba, only compatible with Linux devices
- Samba/Windows Network Share Drive: Network storage; compatible with both Linux and Windows devices. Documentation online may also refer to this as SMB or CIFS; SMB (Server Message Block) is the underlying communication protocol for Samba, CIFS (Common Internet File System) was an attempted rename by Microsoft.

[this section subject to expansion upon request]

# Hardware Description and Management

# Front-End Management

The interface you will most often use to interact with services as an end user and as an administrator is through a web interface. Delegation communication between services can be done in several ways; a common easy-to-implement methodology is allocating a port number to each unique service. While this is done for non-TCP/UDP communication protocols as they tend to have sensible defaults, remembering many ports and their allocations is difficult for the layman as well as the administrator.

An alternative to this structure is to have a so-called reverse-proxy service, which accepts messages from many endpoints, and redirects them to the appropriate services depending on header information. In previous iterations of the server, this was done through Nginx Proxy Manager. While this exposes a useful GUI for management of proxies and endpoints, the underlying configuration mechanism was somewhat obfuscated, making backup and recovery situations difficult to impossible. Additionally, development on the project is performed primarily by a single individual, making updates slow and the future of the project somewhat uncertain. 

The current reverse-proxy service in use by the server is called Caddy. All reverse-proxy information is saved in a single configuration file, called a Caddyfile. Additionally, in 2020, the project was purchased by Ardan Labs (a web API and Software-as-a-Service company), and the original developer hired to continue his work. This means that the software will continue to be developed for some time, and has clear financial backing to allow for it's development. The base project does not contain a web-GUI, however there are several projects that build a GUI on top of Caddy linked in [this issue](https://github.com/caddyserver/caddy/issues/6359) on the Caddy github page, last updated in 2024. 

## Web Endpoint Management

As discussed above, all reverse-proxy information is saved in a single configuration file, called a Caddyfile. Full documentation on the Caddyfile syntax can be found [here](https://caddyserver.com/docs/caddyfile), however adding and removing values is relatively simple. Simply add or remove the relevant section, using the example syntax already present in the file, then run the following command to update the configuration loaded by Caddy without restarting the container:
```bash
sudo docker compose exec -w /etc/caddy caddy caddy reload
```

## Currently Bound Domains

All URLs listed below allow HTTPS communication, and it is recommended to use `https://` when possible. Caddy by default handles certificate generation and updating in the background, without intervention by the user.

| URL | In Use | Service name | Service description |
| --- | --- | --- | --- |
| `audiobook.blizzard.systems` | User-facing with admin controls | Audiobookshelf | audiobook, ebook, and podcast bookshelf |
| `cockpit.blizzard.systems` | Admin-facing | Cockpit | Server management interface |
| `subtitles.blizzard.systems` | Admin-facing | Bazarr | Subtitle management of movies and TV |
| `ci.blizzard.systems` | User-facing | WoodpeckerCI | Continuous Integration and Deployment for Forgejo |
| `home.blizzard.systems` | User-facing | Flame | Landing page and index of publicly accessible services |
| `cookbook.blizzard.systems` | User-facing | Baker's Menagerie | Self-hosted and Menagerie-developed cookbook |
| `git.blizzard.systems` | User-facing with admin controls | Forgejo | Git code forge |
| `jellyfin.blizzard.systems` | User-facing with admin controls | Jellyfin | Media streaming platform |
| `feed.blizzard.systems` | User-facing with admin controls | Miniflux | RSS feed reader and archiver |
| `qbt.blizzard.systems` | Admin-facing | QBittorrent | Download client |
| `indexers.blizzard.systems` | Admin-facing | Prowlarr | *arr indexers |
| `movies.blizzard.systems` | User-facing | Radarr | Movie search |
| `tv.blizzard.systems` | User-facing | Sonarr | TV search |
| `tools.blizzard.systems` | User-facing | ITTools | Software Dev helper tools |

# Back-End Management

## Primary Server

### Update Scheme

### Software Dependencies for Behaviour Replication

### Docker Compose Overview

### Storage Management

#### Hardware Storage Management

#### Exposing Hardware to the OS

#### Exposing Storage to the Network

##### Samba

##### NFS

