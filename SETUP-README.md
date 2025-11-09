# Docker Media Stack - Portable Setup

This is a portable Docker Compose media stack that can run on any host with Docker.

## 📦 What's Included

- **Jellyfin** - Media server
- **Sonarr** - TV show automation
- **Radarr** - Movie automation
- **Prowlarr** - Indexer manager
- **qBittorrent** - Download client
- **Jellyseerr** - Media request system

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose installed
- At least 10GB free space for containers
- Additional space for media storage

### First Time Setup

1. **Clone or copy this directory** to your target machine:
   ```bash
   # The entire C:\docker-media folder
   ```

2. **Review and customize `.env` file**:
   ```bash
   # Adjust timezone, credentials, etc.
   # Paths are relative and will work from any location
   ```

3. **Start the stack**:
   ```bash
   docker compose up -d sonarr radarr prowlarr jellyfin jellyseerr qbittorrent vpn
   ```

4. **Access services**:
   - Jellyfin: http://localhost:8096
   - Sonarr: http://localhost:8989
   - Radarr: http://localhost:7878
   - Prowlarr: http://localhost:9696
   - qBittorrent: http://localhost:8080
   - Jellyseerr: http://localhost:5055

## 🔄 Moving to Another Host

### Option 1: Fresh Start (Recommended)
1. Copy these files to new host:
   - `docker-compose.yml`
   - `docker-compose.override.yml`
   - `.env`
   - Any subdirectories (like `jellyfin/`, `homepage/`, etc.)

2. Create data directory:
   ```bash
   mkdir -p data/media/{movies,tv,music} data/torrents
   ```

3. Start services:
   ```bash
   docker compose up -d sonarr radarr prowlarr jellyfin jellyseerr qbittorrent vpn
   ```

### Option 2: With Existing Data/Config
1. Stop services on old host:
   ```bash
   docker compose down
   ```

2. Copy entire directory to new host (including `data/` folder)

3. On new host, start services:
   ```bash
   docker compose up -d sonarr radarr prowlarr jellyfin jellyseerr qbittorrent vpn
   ```

## 📁 Directory Structure

```
docker-media/
├── docker-compose.yml          # Base compose file (from repo)
├── docker-compose.override.yml # Customizations (no VPN, direct ports)
├── .env                        # Configuration (PORTABLE - uses relative paths)
├── .env.local                  # Backup of your local settings
├── data/                       # Data directory (created automatically)
│   ├── media/
│   │   ├── movies/
│   │   ├── tv/
│   │   └── music/
│   └── torrents/
└── [service folders]           # Config folders created by services
    ├── sonarr/
    ├── radarr/
    ├── prowlarr/
    ├── jellyfin/
    ├── qbittorrent/
    └── jellyseerr/
```

## 🎯 Portability Features

✅ **Portable:**
- All paths use relative references (`./data` instead of `C:/docker-media/data`)
- Services communicate via Docker networking (no hardcoded IPs)
- Configuration stored in `.env` file
- Works on Windows, Linux, or Mac (with Docker)

❌ **Not Automatically Portable:**
- Service configurations (API keys, settings) in `[service]/config` folders
- Downloaded media and torrents in `data/` folder
- If you want to preserve settings, copy the entire directory

## 🔧 Customization

### Change Timezone
Edit `.env`:
```ini
TIMEZONE=America/Los_Angeles  # or Europe/London, etc.
```

### Change qBittorrent Password
Edit `.env`:
```ini
QBITTORRENT_USERNAME=yourusername
QBITTORRENT_PASSWORD=yourpassword
```

Then restart:
```bash
docker compose restart qbittorrent
```

### Use External Storage
Edit `.env` to point to external drive:
```ini
# Windows
DATA_ROOT=E:/media-storage/data

# Linux/Mac
DATA_ROOT=/mnt/external/data
```

## 🛠️ Maintenance Commands

```bash
# View running containers
docker ps

# View logs
docker compose logs -f sonarr

# Restart a service
docker compose restart radarr

# Stop all services
docker compose down

# Update all services
docker compose pull
docker compose up -d sonarr radarr prowlarr jellyfin jellyseerr qbittorrent vpn
```

## 📝 Notes

- **VPN**: Currently disabled. qBittorrent uses direct connection.
- **Traefik**: Currently disabled. Access services via direct ports.
- **Backups**: To backup, copy the entire `docker-media/` folder.
- **API Keys**: Generated on first run and stored in service config folders.

## 🐛 Troubleshooting

### Services won't start
```bash
# Check logs
docker compose logs

# Check if ports are already in use
netstat -an | findstr "8096 8989 7878 9696 8080 5055"  # Windows
netstat -tuln | grep -E "8096|8989|7878|9696|8080|5055"  # Linux/Mac
```

### Permission issues (Linux/Mac)
Make sure `USER_ID` and `GROUP_ID` in `.env` match your user:
```bash
id -u  # Get your user ID
id -g  # Get your group ID
```

### Can't access from other devices
Replace `localhost` with your machine's IP address:
```bash
# Windows
ipconfig

# Linux/Mac  
ip addr show  # or: ifconfig
```

## 📚 Additional Resources

- [TRaSH Guides](https://trash-guides.info/) - Best practices for media automation
- [Jellyfin Documentation](https://jellyfin.org/docs/)
- [Servarr Wiki](https://wiki.servarr.com/) - Sonarr/Radarr/Prowlarr docs
