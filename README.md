# Home Server Infrastructure
Repo to quickly replicate the home server infrastructure (Ubuntu Server) by launching both dockerized and non-dockerized services. The hosted data is obviously not here.

Suggested storage structure:
- in home (hopefully SSD) a `~/homelab` folder where to clone this repo with the docker files and a `~/appdata` folder where to keep local service data (database, cache, config, etc)
- in an HDD the hosted data

In both create a directory per service. 

Both Jellyfin (`/dev/dri`) and Immich (`quicksync` in `extends`) assume an Intel CPU with integrated graphics. Change their docker files accordingly to your hardware.

## 1. Restoring dockerized services
Included services:
- Audiobookshelf (Audiobooks + Podcasts)
- Immich (Photos)
- Jellyfin (Movies + TV Series)
- Kiwix (Offline Wiki)
- Navidrome (Music)
- QbitTorrent (Torrent client)

1. Clone this repository into `~/homelab`
2. Create the `~/appdata` directory with a subdirectory per service (except kiwix - it doesn't need it as it is stateless)
	```
	mkdir ~/appdata
	mkdir ~/appdata/<service>
	```
3. Copy the `.env` file and configure the secrets
	```bash
	cd ~/homelab
	cp .env.example .env
	nano .env
   	```
4. Start the services:
	```bash
	docker compose up -d
	```

## 2. System services
To be reinstalled manually on the new server.

### Tailscale
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

### Cockpit
Web interface on port 9090.
```bash
sudo apt update && sudo apt install -y cockpit
sudo systemctl enable --now cockpit.socket
```

### Syncthing
Web interface on port 8384. Data and configuration in `~/syncthing`.
```bash
sudo apt install syncthing
sudo systemctl enable --now syncthing@$USER.service
```
