# My Docker Media Stack

This is my customized Docker Compose media stack for home media automation, based on [AdrienPoupa/docker-compose-nas](https://github.com/AdrienPoupa/docker-compose-nas).

## ⚡ Quick Start

```bash
# 1. Clone this repository
git clone <your-repo-url> docker-media
cd docker-media

# 2. Create data directories
mkdir -p data/media/{movies,tv,music} data/torrents

# 3. Review and customize .env file
# Adjust timezone, passwords, etc.

# 4. Start services
docker compose up -d sonarr radarr prowlarr jellyfin jellyseerr qbittorrent vpn
```

## 📦 What's Included

- **Jellyfin** (port 8096) - Media server
- **Sonarr** (port 8989) - TV show automation  
- **Radarr** (port 7878) - Movie automation
- **Prowlarr** (port 9696) - Indexer manager
- **qBittorrent** (port 8080) - Download client
- **Jellyseerr** (port 5055) - Media request system

## 🎯 Customizations

This setup includes custom configurations:

- ✅ **Portable paths** - Uses relative paths, works anywhere
- ✅ **No VPN** - Disabled by default (can be re-enabled)
- ✅ **No Traefik** - Direct port access (simpler setup)
- ✅ **Windows-friendly** - Works on Windows, Linux, and Mac

## 📁 Structure

```
docker-media/
├── docker-compose.yml              # Base from upstream
├── docker-compose.override.yml     # My customizations
├── .env                            # Configuration (no secrets)
├── SETUP-README.md                 # Detailed setup guide
└── data/                           # Media and downloads (not in repo)
```

## 🔐 Security Notes

- `.env` file contains no secrets (only uses defaults)
- Change `QBITTORRENT_PASSWORD` after first login
- API keys generated on first run (stored in service configs, not in repo)

## 📖 Documentation

See [SETUP-README.md](SETUP-README.md) for:
- Detailed setup instructions
- How to move to another host
- Troubleshooting guide
- Customization options

## 🙏 Credits

Based on the excellent work by:
- [AdrienPoupa/docker-compose-nas](https://github.com/AdrienPoupa/docker-compose-nas)
- [TRaSH Guides](https://trash-guides.info/) for best practices

## 📝 License

Same as upstream project.
