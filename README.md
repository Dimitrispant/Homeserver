# Raspberry Pi home server

Nine self-hosted apps for a **Raspberry Pi 4** that already runs **Plex Media Server**, all in Docker:
one compose file, one settings file and a ready-made dashboard. Nothing here changes Plex.

| App | What it does | Open it at |
|---|---|---|
| **Homepage** | One start page with links and live status for everything | `http://PI_IP:3000` |
| **Pi-hole** | Blocks ads and trackers for every device in the house | `http://PI_IP:8080/admin` |
| **Tautulli** | Plex statistics: who watches what, history, notifications | `http://PI_IP:8181` |
| **Uptime Kuma** | Checks your apps and devices, alerts you (e.g. on Telegram) when one goes down | `http://PI_IP:3001` |
| **NetAlertX** | Lists every device on your network, alerts you about new ones | `http://PI_IP:20211` |
| **Portainer** | Manage the containers from your browser | `https://PI_IP:9443` |
| **Samba** | A network folder for your computers | Windows `\\PI_IP\Media` · Mac `smb://PI_IP/Media` |
| **qBittorrent** | Downloads torrents straight to your media drive | `http://PI_IP:8090` |
| **Prowlarr** | Searches all your trackers at once, sends results to qBittorrent | `http://PI_IP:9696` |

`PI_IP` = your Pi's address, for example `192.168.1.50`. Together the apps use roughly 1–1.5 GB of RAM.

## What's in this repository

```
homeserver/
├── docker-compose.yml      all nine apps
├── .env.example            template for your settings (copy to .env)
├── homepage/config/        dashboard: tiles, info widgets, look
├── .gitignore              keeps secrets and app data out of git
└── README.md
```

On first start each app creates its own data folder here (`pihole/`, `tautulli/`, `uptime-kuma/`, `portainer/`, `qbittorrent/`, `prowlarr/`).
Those folders and your `.env` hold passwords, API keys and databases, so **`.gitignore` only lets the files above into git**.
If you add a new file you want in the repository, add a `!/path/to/file` line for it in `.gitignore`.

---

## Step 1 – Check the Pi

Run these over SSH and note the answers:

```bash
dpkg --print-architecture   # must say arm64 (armhf = 32-bit, these apps need 64-bit Raspberry Pi OS)
hostname -I                 # the first address is your PI_IP
id                          # uid=1000 ... gid=1000 (if different, you'll change PUID/PGID)
ip route | grep default     # "dev eth0" = cable, "dev wlan0" = Wi-Fi (needed for NetAlertX)
lsblk -f                    # your drives: where the media drive is mounted, its UUID and type
```

Not sure where your media is? In Plex: *Settings → Manage → Libraries*, edit a library, and the *Add folders* tab shows its path.

**Give the Pi a fixed address.** In your router, look for *DHCP reservation*, *static lease* or *address reservation*, and reserve the Pi's current IP. Pi-hole and all the links depend on it never changing.

## Step 2 – Mount your media drive at boot

Skip this if your media drive is already mounted from `/etc/fstab` (for example at `/mnt/media`).

If it's a USB drive that the desktop mounts when you log in (under `/media/<user>/...`), make the Pi mount it at boot instead.
Docker starts **before** you log in. Without this, the network share would be empty after a reboot. Docker could even create an empty folder at that path, so the desktop would mount the drive under a different name and Plex would lose its library.

See how the drive is mounted now (use your own path):

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /media/pi/1234ABCD5678EF90
```

Then add a line to `/etc/fstab` that mounts it at the **same path** with the **same type and options**, plus a few extras.
Example for an NTFS drive using the `ntfs3` driver (replace the UUID, path and options with yours):

```bash
sudo cp /etc/fstab /etc/fstab.backup
printf '\nUUID=1234ABCD5678EF90  /media/pi/1234ABCD5678EF90  ntfs3  nosuid,nodev,uid=1000,gid=1000,iocharset=utf8,nofail,x-systemd.device-timeout=30s,x-systemd.before=docker.service,x-systemd.before=plexmediaserver.service  0  0\n' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo findmnt --verify
```

For an ext4 drive, the options part would be `defaults,nofail,x-systemd.device-timeout=30s,x-systemd.before=docker.service,x-systemd.before=plexmediaserver.service`.

| Extra option | What it does |
|---|---|
| `nofail` | The Pi still starts normally if the drive is unplugged |
| `x-systemd.before=docker.service` / `…plexmediaserver.service` | Docker and Plex wait for the drive before starting |
| `x-systemd.device-timeout=30s` | …but only for 30 seconds if it's missing |

`findmnt --verify` must report **0 errors**. A warning like *"ntfs3 does not match with on-disk ntfs"* is normal: `ntfs3` is the driver's name, `ntfs` the disk format.
Reboot, reconnect and check (again with your path):

```bash
sudo reboot
systemctl status "$(systemd-escape -p --suffix=mount /media/pi/1234ABCD5678EF90)" --no-pager
```

You want `Loaded: loaded (/etc/fstab; generated)` and `Active: active (mounted)`. Then play something in Plex.
To undo: `sudo cp /etc/fstab.backup /etc/fstab` and reboot.

**Lock the empty folder underneath.** The drive is mounted on top of an ordinary folder on the SD card. If the drive is ever missing, apps write into that folder instead and fill up the SD card. Those files then seem to vanish once the drive is back on top of them.
Locking the empty folder prevents this. Without the drive, qBittorrent simply won't start and the network share is empty.

```bash
sudo systemctl stop plexmediaserver
sudo umount /media/pi/1234ABCD5678EF90
sudo ls -A /media/pi/1234ABCD5678EF90      # must print nothing (if it lists anything, see "Media drive problems")
mountpoint -q /media/pi/1234ABCD5678EF90 || sudo chattr +i /media/pi/1234ABCD5678EF90
sudo mount /media/pi/1234ABCD5678EF90
sudo systemctl start plexmediaserver
```

The `mountpoint -q … ||` part only runs the lock while the drive is really unmounted, so it can't touch the drive itself.
To remove the lock later, unmount the drive and run the same `chattr` command with `-i`.

## Step 3 – Install Docker

Skip this if `docker compose version` already works.

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

Close the SSH session and reconnect so the group change applies, then check: `docker compose version`.

## Step 4 – Get the files

```bash
git clone https://github.com/YOUR_USER/homeserver.git ~/homeserver
cd ~/homeserver
```

(Or download the ZIP from GitHub, copy it to the Pi and unzip it as `~/homeserver`.)

## Step 5 – Enter your settings

```bash
cp .env.example .env
nano .env
chmod 600 .env
```

Change `PI_IP`, `PIHOLE_PASSWORD`, `SHARE_PATH` (the media path from step 2), `SAMBA_USER`, `SAMBA_PASSWORD`, and `PUID`/`PGID` if `id` didn't show 1000.
Leave the dashboard keys at the bottom empty for now. To make a random password: `tr -dc 'A-Za-z0-9' </dev/urandom | head -c 20; echo`

Create the folder qBittorrent downloads into (inside `SHARE_PATH`):

```bash
mkdir -p "$(grep '^SHARE_PATH=' .env | cut -d= -f2-)/Downloads"
```

## Step 6 – Start everything

Make sure nothing else is using the DNS and file-sharing ports. This should print nothing:

```bash
sudo ss -tulpn | grep -E ':(53|445) '
```

```bash
docker compose up -d
docker compose ps
```

The first start downloads about 2 GB, so give it a few minutes. Every app should show `Up` / `running`.
Open the dashboard at **`http://PI_IP:3000`**. Some tiles say *API Error* until step 8. That's expected.

## Step 7 – First-time setup of each app

### Portainer (do this one first)
Portainer only accepts its first setup **within 5 minutes of starting**. If more time has passed, run `docker restart portainer` first.

1. Get the one-time setup token: `docker logs portainer 2>&1 | grep setup_token`
2. Open `https://PI_IP:9443`. The browser warns about the certificate (Portainer makes its own), so choose *Advanced → Continue*.
3. Paste the token and create your admin user. The password must be at least 12 characters.
4. Click **Get Started** to manage the Docker on this Pi.

If you see *"timed out for security purposes"*: `docker restart portainer`, get the **new** token and try again.

### Pi-hole
Open `http://PI_IP:8080/admin` and log in with `PIHOLE_PASSWORD`. Blocking for the whole house comes in step 9.

### Tautulli
New installs (Tautulli 2.19+) start with a **temporary login** written to the log:

```bash
docker logs tautulli 2>&1 | grep "Username:"
```

Log in at `http://PI_IP:8181` with it. In the wizard's **Authentication** step, set your own username and password (this replaces the temporary one).
Then *Sign In with Plex* (allow pop-ups if nothing opens) and set the Plex server to IP `PI_IP`, port `32400`.

### Uptime Kuma
Open `http://PI_IP:3001`. If it asks which database to use, pick **SQLite**. Create your admin user, then add monitors with **Add New Monitor**:

| Name | Monitor type | What to fill in |
|---|---|---|
| Internet | Ping | Hostname `1.1.1.1` |
| Router | Ping | Your router's address, e.g. `192.168.1.1` |
| Plex | HTTP(s) | URL `http://PI_IP:32400/identity` |
| Pi-hole | DNS | Hostname `google.com`, Resolver Server `PI_IP` |
| Network share | TCP Port | Hostname `PI_IP`, Port `445` |

**Alerts on Telegram** (free, no app password needed):
1. In Telegram, open **@BotFather** (blue verified tick), send `/newbot`, choose a name and a username ending in `bot`.
2. Copy the **token** it gives you. Treat it like a password.
3. Open your new bot from BotFather's message and press **Start**.
4. In Uptime Kuma: *Settings → Notifications → Set Up Notification* → Notification Type **Telegram** → paste the **Bot Token** → click **Auto Get** next to Chat ID.
5. Tick **Default enabled** and **Apply on all existing monitors**, click **Test**, then **Save**.

If *Auto Get* says *"Chat ID is not found"*, send your bot any message and click it again.
(E-mail through Gmail also works with Notification Type *Email (SMTP)*, but it needs a Google **app password**, which some accounts can't create.)

**For the dashboard tile:** *Status Pages → New Status Page*, name `Home`, slug **`home`**, add your monitors, *Save*.

### NetAlertX
Open `http://PI_IP:20211` → **Settings**, type `SCAN_SUBNETS` in the *Filter Settings* box, remove the examples and add your network:

```
192.168.1.0/24 --interface=eth0
```

Use `wlan0` if the Pi is on Wi-Fi, and `192.168.0.0/24` if your addresses start with `192.168.0.`. Save.
Devices appear after the first scan (a few minutes). For alerts about new devices, turn on one of the notification methods in Settings.

### Samba (network folder)
- **Windows:** in File Explorer's address bar type `\\PI_IP\Media`, log in with `SAMBA_USER` / `SAMBA_PASSWORD`, tick *Remember my credentials*. Right-click → *Map network drive* gives it a drive letter.
- **Mac:** Finder → *Go → Connect to Server* → `smb://PI_IP/Media`.

The Pi won't appear by itself under *Network* in Windows, so type the address.

### qBittorrent
1. Get the temporary password (user `admin`): `docker logs qbittorrent 2>&1 | grep -i "temporary password"`
2. Log in at `http://PI_IP:8090`.
3. *Tools → Options → Web UI*: set your own username and password. Otherwise a new temporary one is made at every restart.

Downloads land in the **Downloads** folder of your media drive, which you can see through the network share. Drag finished films into *Movies* and Plex picks them up. It's the same drive, so the move is instant.
Optional, for faster downloads: in your router, forward port **6881** (TCP and UDP) to the Pi.

### Prowlarr
1. Open `http://PI_IP:9696`. It first asks you to set up a login: choose **Forms (Login Page)**, pick a username and password.
2. **Connect qBittorrent:** *Settings → Download Clients → +* → **qBittorrent**, Host `qbittorrent`, Port `8090`, your qBittorrent username and password. Click *Test*, then *Save*.
3. **Add trackers:** *Indexers → Add Indexer*, search by name. For example, **Internet Archive** has public-domain films, concerts and audiobooks, and **LinuxTracker** has Linux downloads. Add any tracker you're a member of the same way.
4. **Search:** *Search* in the left menu, then click the download icon on a result to send it to qBittorrent.

Some tracker sites block automated searches, so they won't work in Prowlarr even if they open in your browser. Only download what you're allowed to.

## Step 8 – Connect the dashboard tiles

The Pi-hole tile works right away. For the others, copy these into the bottom of `.env`:

| `.env` line | Where to find it |
|---|---|
| `TAUTULLI_API_KEY` | Tautulli: *Settings → Web Interface → API*. Click *Generate* if it's empty, then *Save*. |
| `PORTAINER_API_KEY` | Portainer: user menu (top right) → *My account* → *Access tokens* → *Add access token* (starts with `ptr_`) |
| `PORTAINER_ENV_ID` | Portainer: click your environment. In `.../#!/3/docker/dashboard` the ID is **3**. |
| `NETALERTX_API_TOKEN` | NetAlertX: *Settings*, filter `API_TOKEN` (starts with `t_`) |
| `QBIT_API_KEY` | qBittorrent: *Tools → Options → Web UI → Authentication → API Key* (generate one, *Save*) |
| `PROWLARR_API_KEY` | Prowlarr: *Settings → General → Security → API Key* |

Uptime Kuma needs no key, only the status page with slug `home`.

```bash
nano .env
docker compose up -d
```

Only the dashboard restarts. Reload it and the tiles show live numbers.

## Step 9 – Turn on ad-blocking for the whole house

**1. Make the Pi itself use a normal DNS server**, so it never depends on its own Pi-hole:

```bash
nmcli -t -f NAME,DEVICE connection show --active
```

Take the name before `:` on the line ending in `:eth0` or `:wlan0` (e.g. `Wired connection 1` or `preconfigured`):

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes ipv4.dns "1.1.1.1 9.9.9.9"
sudo reboot
```

**2. Point your router at Pi-hole.** In the router's *DHCP* / *LAN* settings, set the **DNS server** to `PI_IP` and remove any second one. Otherwise devices sometimes skip Pi-hole.

**3. Reconnect your devices** (Wi-Fi off and on). The Pi-hole dashboard starts counting queries.

If your network uses **IPv6** (`hostname -I` shows a second, long address), the router may also hand out its own IPv6 DNS, which skips Pi-hole. Look for an IPv6 DNS setting in the router.
**Router won't let you change DNS?** Set the DNS by hand on your main devices, or let Pi-hole hand out addresses (DHCP) instead of the router. That needs host networking and `NET_ADMIN` for the Pi-hole container.

---

## Everyday use (run inside `~/homeserver`)

| What | Command |
|---|---|
| See what's running | `docker compose ps` |
| Update all apps (about once a month) | `docker compose pull && docker compose up -d && docker image prune -f` |
| Read one app's log | `docker compose logs -f --tail 50 pihole` (Ctrl+C to exit) |
| Restart one app | `docker compose restart tautulli` |

⚠️ Don't stop Pi-hole to "turn off" ad-blocking. Devices that use it would lose the internet. Use **Disable blocking** in the Pi-hole admin page instead.

## Backup

The SD card is the part most likely to fail, so keep backups **off** it, for example on the media drive.
Everything for these apps lives in `~/homeserver`. NetAlertX's device list is in a Docker volume, but it rebuilds itself.
Plex keeps its library and watch history in `/var/lib/plexmediaserver`.

```bash
DRIVE=/media/pi/1234ABCD5678EF90     # your media drive (SHARE_PATH)
mkdir -p "${DRIVE:?}/Backups"
sudo tar czf - -C ~ homeserver > "${DRIVE:?}/Backups/homeserver-$(date +%F).tar.gz"
sudo systemctl stop plexmediaserver
sudo tar czf - -C /var/lib plexmediaserver > "${DRIVE:?}/Backups/plex-$(date +%F).tar.gz"
sudo systemctl start plexmediaserver
```

`tar` runs with `sudo` so it can read everything, but the backup files themselves are written as your user, so you can still move or delete them over the network share.

The Plex backup can be several GB because of artwork and thumbnails.
The backups contain your passwords and keys. Everyone with the Samba login can see the drive, so move them somewhere private if that matters, and **don't** put them on GitHub.

## If something doesn't work

- **Dashboard says "Host validation failed"**: you opened it with a different address than `PI_IP`. Add that address to `HOMEPAGE_ALLOWED_HOSTS` in `docker-compose.yml` (comma-separated, no spaces), then `docker compose up -d`.
- **A tile says "API Error"**: its key in `.env` is missing or wrong, or you didn't run `docker compose up -d` after editing.
- **Portainer tile: "Unable to find an environment with the specified identifier"**: `PORTAINER_ENV_ID` is wrong. Read it from Portainer's address bar (step 8).
- **Tautulli asks for a password you never set**: that's the temporary login, see step 7.
- **Ads still appear on some devices**: the browser may use its own *Secure DNS / DNS over HTTPS* (turn it off in its privacy settings), or the router hands out an IPv6 DNS (step 9).
- **NetAlertX finds no devices**: check `SCAN_SUBNETS`. The interface (`eth0` / `wlan0`) and the network must match the Pi.
- **The media drive isn't mounted, the share is empty, qBittorrent won't start, or downloads "vanished"**: see [Media drive problems](#media-drive-problems).
- **"Permission denied" when moving or deleting files in the network share**, or **qBittorrent can't save files**: see [Permission denied on the drive](#permission-denied-on-the-drive).
- **CPU temperature stays empty on the dashboard**: some setups don't expose it to containers. It's harmless.
- **"Permission denied" when editing files in `homepage/config`**: use `sudo nano`.
- **An app keeps restarting**: `docker compose logs --tail 100 APPNAME` usually says why.

---

## Media drive problems

The commands in this section use two values. Set them first, in the same terminal:

```bash
DRIVE=/media/pi/1234ABCD5678EF90     # where the drive is mounted (your SHARE_PATH)
UUID=1234ABCD5678EF90                # the drive's UUID, from lsblk -f
cd ~/homeserver
```

If you open a new terminal, set them again. When they're missing, the commands stop with *parameter null or not set* instead of doing something wrong.

### 1. Find out why the drive didn't mount

```bash
findmnt "${DRIVE:?}" || echo "NOT MOUNTED"
lsblk -f
sudo dmesg | grep -i -E "ntfs3|usb|sd[a-z]" | tail -20
journalctl -b -u "$(systemd-escape -p --suffix=mount "${DRIVE:?}")" --no-pager | tail -10
vcgencmd get_throttled
```

| What you see | What it means | Fix |
|---|---|---|
| `volume is dirty and "force" flag is not set`. The desktop says *wrong fs type, bad option, bad superblock*. | The drive wasn't disconnected cleanly (power cut, unplugged, crash) | [A](#a-clear-the-dirty-mark) |
| The drive is missing from `lsblk`, or the log says *Timed out waiting for device* | The drive wasn't detected, or was too slow to start | [B](#b-drive-not-found-or-too-slow) |
| `throttled=` shows anything other than `0x0` | The Pi doesn't get enough power, which can make USB drives drop out | [B](#b-drive-not-found-or-too-slow) |
| `$Volume is corrupted`, I/O errors, or `ntfsfix` can't fix the volume | Real damage on the drive | [C](#c-real-errors-check-the-drive-on-windows) |

### A. Clear the "dirty" mark

This is the most common case. Linux won't write to an NTFS drive that wasn't closed properly until the mark is cleared. Your files are not lost.

```bash
sudo systemctl stop plexmediaserver
docker compose stop qbittorrent samba homepage
sudo apt install -y ntfs-3g                      # provides ntfsfix
sudo ntfsfix -d "/dev/disk/by-uuid/${UUID:?}"    # must end with "processed successfully"
sudo mount "${DRIVE:?}" && findmnt "${DRIVE:?}"
```

`findmnt` should show the drive with `ntfs3`. Continue with [After the drive is back](#after-the-drive-is-back).
`ntfsfix` only clears the mark and fixes small problems. If it says it can't fix the volume, or this keeps happening, check the drive on Windows ([C](#c-real-errors-check-the-drive-on-windows)).
For an **ext4** drive, the equivalent is `sudo fsck -f "/dev/disk/by-uuid/${UUID:?}"` while it's unmounted.

### B. Drive not found or too slow

1. **Power:** `vcgencmd get_throttled` must say `throttled=0x0`. If it doesn't, use the official Raspberry Pi power supply, and give a USB hard drive its own power (a powered USB hub or the drive's own adapter).
2. **Reconnect:** unplug the drive, plug it back in, wait about 10 seconds and run `lsblk -f`. Once it's listed, run `sudo mount "${DRIVE:?}"`.
3. **Too slow at boot:** if the drive works once it's up but misses the start, give it 90 seconds instead of 30:
   ```bash
   sudo cp /etc/fstab /etc/fstab.backup
   sudo sed -i 's/x-systemd.device-timeout=30s/x-systemd.device-timeout=90s/' /etc/fstab
   sudo systemctl daemon-reload
   ```

Then continue with [After the drive is back](#after-the-drive-is-back).

### C. Real errors: check the drive on Windows

Linux can't fully check or repair NTFS. Connect the drive to a Windows PC and run `chkdsk` (see [Using the drive on another computer](#using-the-drive-on-another-computer)), then bring it back to the Pi.

### After the drive is back

```bash
docker compose up -d                                 # starts anything that refused to start without the drive
docker compose restart samba homepage qbittorrent    # so they see the drive, not the empty folder
sudo systemctl restart plexmediaserver
```

If some films show as unavailable in Plex, run *Scan Library Files* once. In qBittorrent, *Force recheck* any torrents that show errors.

### Files saved to the SD card while the drive was missing

This can only happen if the folder under the drive isn't locked (step 2). Signs: downloads or copied files "vanish" once the drive is back, or the SD card is suddenly full (`df -h /`).
The files are still on the SD card, hidden under the drive.

1. **Look underneath.** Stop the apps and unmount the drive:
   ```bash
   docker compose stop qbittorrent samba homepage
   sudo systemctl stop plexmediaserver
   sudo umount "${DRIVE:?}"
   sudo ls -lA "${DRIVE:?}"; sudo du -sh "${DRIVE:?}"
   ```
   This shows what's hidden on the SD card and how big it is. **Stop here** if `umount` says *target is busy*, or if you see your real folders (Movies, Music, …). That means the drive is still mounted.
2. **Move it aside and lock the folder.** This is instant, because it stays on the SD card:
   ```bash
   mountpoint -q "${DRIVE:?}" || { sudo mkdir -p ~/rescued && sudo find "${DRIVE:?}" -mindepth 1 -maxdepth 1 -exec mv -t ~/rescued {} + ; }
   mountpoint -q "${DRIVE:?}" || sudo chattr +i "${DRIVE:?}"
   ```
3. **Mount the drive and copy the files onto it.** They go to the same place on the drive (for example `Downloads`) and belong to your user:
   ```bash
   sudo mount "${DRIVE:?}" && findmnt "${DRIVE:?}"
   sudo apt install -y rsync
   sudo rsync -rt --chown="$(id -un):$(id -gn)" --remove-source-files --info=progress2 ~/rescued/ "${DRIVE:?}/"
   sudo find ~/rescued -depth -type d -empty -delete
   ls ~/rescued 2>/dev/null || echo "all moved"
   ```
   Each file is removed from the SD card as soon as it's copied. If the connection drops, run the `rsync` line again.
4. **Start everything** with [After the drive is back](#after-the-drive-is-back), then check that `df -h /` shows the space free again.

### Permission denied on the drive

The Linux NTFS driver remembers which Linux user created each file. Anything a `sudo` command created on the drive belongs to **root**, but Samba and qBittorrent work as your user. Give those files back:

```bash
sudo find "${DRIVE:?}" -user root -exec chown "$(id -un):$(id -gn)" {} +
sudo find "${DRIVE:?}" -user root | head          # should print nothing
```

The first line can take a minute or two, because it scans the whole drive. The change is saved on the drive, so it stays after a reboot.

---

## Using the drive on another computer

The media drive is a normal NTFS disk, so you can plug it into another computer if the Pi breaks.

**Before unplugging it from the Pi:** if the Pi still runs, shut it down with `sudo shutdown now` and wait until the green light stops blinking. If the Pi is dead, just unplug the drive. It will probably be marked "dirty", and the steps below deal with that.

### Windows (easiest: NTFS is Windows' own format)
1. Plug the drive in. If Windows offers to **Scan and fix** it, accept.
2. For a full check, or if it won't open: open *Command Prompt* as administrator and run `chkdsk E: /f`, using the drive's letter instead of `E:`.
3. Movies, Music and Downloads are ordinary folders. Windows ignores the Linux owner information the Pi stores.
4. Before unplugging, **Eject** the drive (*Safely Remove Hardware*). Don't leave it plugged in while Windows shuts down. With *Fast Startup* on, Windows can leave the drive half-closed, and the Pi will refuse to mount it.

### Mac
macOS can read NTFS but not write to it. You can copy files off, but you can't add or change anything without an extra NTFS driver. Eject the drive before unplugging.

### Another Linux computer or a new Pi

```bash
lsblk -f                                     # find the drive (FSTYPE ntfs) and its UUID
sudo mkdir -p /mnt/media
sudo mount -t ntfs3 -o ro,uid=$(id -u),gid=$(id -g) /dev/disk/by-uuid/1234ABCD5678EF90 /mnt/media
```

`ro` mounts it read-only. That works even when the drive is marked dirty, and it can't harm it.
To write to it: `sudo umount /mnt/media`, then `sudo ntfsfix -d /dev/disk/by-uuid/1234ABCD5678EF90`, and mount it again without `ro,`.
On older Linux without `ntfs3`, install `ntfs-3g` and use `-t ntfs-3g`. Run `sudo umount /mnt/media` before unplugging.

### Watching your films meanwhile
Install Plex Media Server on that computer and add the Movies and Music folders as libraries. Plex builds the library from scratch. Your watch history stays in the Pi's Plex data and in your [Plex backup](#backup).

### Putting the drive back on the Pi
Eject or unmount it on the other computer, plug it into the Pi and start the Pi. The drive keeps the same UUID, so it mounts by itself. If it doesn't, see [Media drive problems](#media-drive-problems).

---

## Rebuilding on a new SD card or a new Pi

You need the media drive, this repository and, ideally, the backups from [Backup](#backup).

1. **Install 64-bit Raspberry Pi OS with the same username as before.** That keeps the drive's path (`/media/<user>/…`) the same, so Plex and `SHARE_PATH` don't change. Then install Plex Media Server.
2. **New Pi?** Update the address reservation in your router to the new Pi, so it gets the same IP. Pi-hole, the links and `.env` all depend on it.
3. **Mount the drive:** do steps 1–3 of this README with the **same UUID and path** in `/etc/fstab`, including the lock.
4. **Restore the apps** (Docker is installed in step 3):
   ```bash
   sudo tar xzf /media/<user>/<drive>/Backups/homeserver-DATE.tar.gz -C ~
   cd ~/homeserver && docker compose up -d
   ```
   Without a backup: clone the repository (step 4), create `.env` again (step 5) and redo step 7.
5. **Restore Plex** (if you have a Plex backup). Your libraries, watch history and settings come back, because the media is at the same path:
   ```bash
   sudo systemctl stop plexmediaserver
   sudo tar xzf /media/<user>/<drive>/Backups/plex-DATE.tar.gz -C /var/lib
   sudo chown -R plex:plex /var/lib/plexmediaserver
   sudo systemctl start plexmediaserver
   ```
