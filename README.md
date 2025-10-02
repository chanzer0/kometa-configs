# Kometa Configuration Repository

A comprehensive Kometa configuration setup for automated Plex library management, collection creation, and metadata organization. This repository serves as both a changelog for my personal Kometa configurations and a sharing platform for others looking to build similar setups.

## Table of Contents

- [What is Kometa?](#what-is-kometa)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration Overview](#configuration-overview)
- [Collections & Metadata Files](#collections--metadata-files)
- [Environment Variables](#environment-variables)
- [Customization Guide](#customization-guide)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)
- [Credits & Acknowledgments](#credits--acknowledgments)

---

## What is Kometa?

[Kometa](https://kometa.wiki/) (formerly Plex Meta Manager) is a powerful Python-based tool that manages metadata, collections, overlays, and playlists for your Plex Media Server. It automates the creation and maintenance of collections, applies custom artwork, manages metadata, and keeps your Plex libraries organized and visually appealing.

### Key Capabilities

- **Automated Collections**: Create dynamic collections based on genres, directors, studios, awards, and more
- **Custom Metadata**: Apply custom posters, backgrounds, and metadata to your media
- **Overlays**: Add visual overlays to posters (ratings, resolution, audio formats, etc.)
- **Playlists**: Generate smart playlists across multiple libraries
- **Third-Party Integrations**: Connect with TMDb, Trakt, Letterboxd, MDBList, Radarr, Sonarr, and more

---

## Features

This configuration includes:

### 🎬 Movie Collections

- **Genre Collections**: 80+ genre-based collections (Action, Sci-Fi, Horror, etc.)
- **Studio Collections**: A24, NEON, Pixar, Studio Ghibli, Warner Bros, and more
- **Director Collections**: Christopher Nolan, Quentin Tarantino, Wes Anderson, and others
- **Award Collections**: Oscar Best Picture winners and other award categories
- **Seasonal Collections**: Christmas and Halloween movies with visibility schedules
- **Letterboxd Lists**: Curated collections from Letterboxd community

### ⚙️ Smart Configuration

- Template-based system for easy maintenance and scalability
- Automated poster management from ThePosterDB
- Integration with multiple metadata sources (Trakt, IMDb, Letterboxd)
- Scheduled visibility for seasonal content
- Hidden collections to keep library clean

### 🔗 Service Integrations

- **Plex**: Core media server connection
- **TMDb**: Movie and TV show metadata
- **Trakt**: User lists and tracking
- **MDBList**: Additional list support
- **Tautulli**: Analytics integration
- **Notifiarr**: Notifications and webhooks
- *(Optional)* Radarr & Sonarr for automated media management

---

## Prerequisites

### Required

1. **Plex Media Server** - A running Plex server with at least one library
2. **TMDb API Key** - Free from [The Movie Database](https://www.themoviedb.org/settings/api)
3. **Python 3.8+** - To run Kometa
4. **Docker** (recommended) - For containerized deployment

### Optional Services

- [Trakt.tv](https://trakt.tv) account for list syncing
- [MDBList](https://mdblist.com/) API key
- [Tautulli](https://tautulli.com/) for analytics
- [Notifiarr](https://notifiarr.com/) for notifications
- [Radarr](https://radarr.video/) / [Sonarr](https://sonarr.tv/) for automation

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/kometa-configs.git
cd kometa-configs
```

### 2. Set Up Environment Variables

Copy the config file and replace all placeholder values with your actual credentials:

```yaml
# In config.yml, replace these placeholders:
<<PLEX_TOKEN>>          # Your Plex authentication token
<<TMDB_API_KEY>>        # Your TMDb API key
<<TAUTULLI_API_KEY>>    # Your Tautulli API key (optional)
<<NOTIFIARR_API_KEY>>   # Your Notifiarr API key (optional)
<<TRAKT_CLIENT_ID>>     # Your Trakt client ID (optional)
<<TRAKT_CLIENT_SECRET>> # Your Trakt client secret (optional)
<<MDBLIST_API_KEY>>     # Your MDBList API key (optional)
```

See [Environment Variables](#environment-variables) section for details on obtaining these values.

### 3. Run Kometa

#### Using Docker (Recommended)

```bash
docker run -d \
  --name kometa \
  -v /path/to/kometa-configs:/config \
  -e TZ=America/New_York \
  kometateam/kometa:latest
```

#### Using Python

```bash
pip install -r requirements.txt
python kometa.py --run
```

### 4. Verify Installation

Check your Plex library - collections should start appearing based on your configuration!

---

## Configuration Overview

### File Structure

```
kometa-configs/
├── config.yml                    # Main configuration file
├── collections/
│   └── movies/
│       ├── genres.yml            # Genre-based collections
│       ├── studios.yml           # Studio-based collections
│       ├── directors.yml         # Director collections
│       ├── oscars.yml            # Award collections
│       ├── seasonal.yml          # Holiday/seasonal collections
│       └── letterboxd.yml        # Letterboxd community lists
└── README.md                     # This file
```

### Main Configuration (`config.yml`)

The `config.yml` file contains:

1. **Plex Configuration**: Server connection and settings
2. **TMDb Configuration**: Metadata provider settings
3. **Library Definitions**: Which libraries to manage and their collection files
4. **Settings**: Global behavior, caching, assets, and display options
5. **Service Integrations**: Third-party service connections
6. **Webhooks**: Notification endpoints for events

### Key Settings Explained

#### Run Order
```yaml
run_order:
  - operations  # Perform operations first
  - metadata    # Apply metadata
  - collections # Build collections
  - overlays    # Apply overlays
```

#### Asset Management
```yaml
asset_directory:
  - config/assets           # Custom poster/background location
asset_folders: true         # Use folder-based assets
create_asset_folders: false # Don't auto-create folders
```

#### Collection Behavior
```yaml
sync_mode: append           # Add items without removing
minimum_items: 1            # Only create collections with 1+ items
delete_below_minimum: true  # Remove collections below minimum
default_collection_order: release # Sort by release date
```

---

## Collections & Metadata Files

### Genre Collections (`collections/movies/genres.yml`)

Creates collections for 80+ movie genres using IMDb interest searches:

- **Template-based**: Single template for consistency
- **IMDb Integration**: Uses IMDb interests for accurate categorization
- **Custom Posters**: ThePosterDB artwork where available
- **Smart Summaries**: Descriptive summaries for each genre

**Example:**
```yaml
Sci-Fi:
  template:
    name: Genre
    interest: sci_fi
    url_poster: https://theposterdb.com/api/assets/69223
    summary: "Imaginative films exploring futuristic technology..."
```

### Studio Collections (`collections/movies/studios.yml`)

Curated collections from notable studios:

- A24 - Independent art house films
- Studio Ghibli - Japanese animation classics
- Pixar - Family animated features
- NEON - Avant-garde cinema
- And more...

### Director Collections (`collections/movies/directors.yml`)

Filmography collections for acclaimed directors:

- Christopher Nolan - Mind-bending narratives
- Quentin Tarantino - Stylized crime films
- Wes Anderson - Whimsical visual storytelling
- And more...

### Seasonal Collections (`collections/movies/seasonal.yml`)

Holiday-themed collections with scheduled visibility:

```yaml
Christmas:
  visible_home: range(12/01-12/31)    # Only visible in December
  visible_shared: range(12/01-12/31)  # For shared users too
```

### Letterboxd Collections (`collections/movies/letterboxd.yml`)

Community-curated lists from Letterboxd:

- "The City is a Character" - Urban cinema
- "Anxiety Inducing Cinema" - Tension masterpieces
- "A+ Color Palettes" - Visual excellence
- And more...

---

## Environment Variables

All sensitive credentials have been replaced with placeholders for security. Here's how to obtain each value:

### Plex Token (`<<PLEX_TOKEN>>`)

1. Sign in to Plex Web App
2. Open any media item
3. Click "Get Info" → "View XML"
4. Look for `X-Plex-Token` in the URL

[Detailed Guide](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)

### TMDb API Key (`<<TMDB_API_KEY>>`)

1. Create a free account at [themoviedb.org](https://www.themoviedb.org/signup)
2. Go to Settings → API
3. Request an API key (select "Developer")
4. Copy your API key (v3 auth)

### Trakt Authentication (`<<TRAKT_*>>`)

1. Create a Trakt application at [trakt.tv/oauth/applications](https://trakt.tv/oauth/applications)
2. Set redirect URI to `urn:ietf:wg:oauth:2.0:oob`
3. Get your Client ID and Client Secret
4. Run Kometa once - it will generate a PIN authentication URL
5. Authorize and paste the PIN back
6. Kometa will automatically populate access tokens

### MDBList API Key (`<<MDBLIST_API_KEY>>`)

1. Sign up at [mdblist.com](https://mdblist.com/)
2. Go to your profile settings
3. Generate an API key

### Tautulli API Key (`<<TAUTULLI_API_KEY>>`)

1. Open Tautulli web interface
2. Settings → Web Interface
3. Copy the API key

### Notifiarr API Key (`<<NOTIFIARR_API_KEY>>`)

1. Sign up at [notifiarr.com](https://notifiarr.com/)
2. Go to Profile → API
3. Generate an API key

---

## Customization Guide

### Adding New Collections

1. **Choose a collection file** (or create a new one)
2. **Use existing templates** for consistency:

```yaml
collections:
  Your Collection Name:
    template:
      name: Genre  # or Studio, Director, etc.
      # Template-specific parameters
      trakt_list: https://trakt.tv/users/username/lists/listname
      url_poster: https://theposterdb.com/api/assets/POSTER_ID
      summary: "Your collection description here"
```

### Modifying Templates

Templates are defined at the top of each file:

```yaml
templates:
  TemplateName:
    optional:
      - parameter1
      - parameter2
    # Default template configuration
    sort_title: "<<collection_name>>"
    collection_mode: hide
```

### Custom Posters

1. Find posters on [ThePosterDB](https://theposterdb.com/)
2. Right-click poster → "Copy image address"
3. Use the URL in your collection:

```yaml
url_poster: https://theposterdb.com/api/assets/POSTER_ID
```

### Scheduling Collections

Use date ranges for seasonal visibility:

```yaml
visible_home: range(10/01-10/31)      # October only
visible_shared: range(12/01-01/15)    # Dec 1 - Jan 15
schedule: yearly(07/04)                # Only on July 4th
```

### Changing Collection Behavior

In `config.yml`, adjust settings:

```yaml
settings:
  sync_mode: sync          # sync = remove items not in list
                           # append = only add items

  collection_mode: hide    # hide = hidden from library view
                           # default = normal display
                           # hide_items = hide individual items

  minimum_items: 2         # Only create if 2+ items exist
```

---

## Troubleshooting

### Collections Not Appearing

1. **Check Kometa logs** for errors
2. **Verify API keys** are correct
3. **Ensure minimum_items** threshold is met
4. **Check library names** match exactly (case-sensitive)

### Posters Not Loading

1. **Verify URL** is accessible
2. **Check asset_directory** path is correct
3. **Enable asset logging** in settings:
   ```yaml
   show_asset_not_needed: true
   show_missing_assets: true
   ```

### Slow Performance

1. **Enable caching**:
   ```yaml
   cache: true
   cache_expiration: 60
   ```
2. **Increase timeout values**
3. **Run less frequently** (use scheduling)
4. **Reduce concurrent operations**

### API Rate Limits

If you hit rate limits:

1. **Increase delays**: `run_again_delay: 5`
2. **Reduce collection files** processed per run
3. **Use caching** to minimize API calls
4. **Schedule runs** during off-peak hours

### Common Error Messages

| Error | Solution |
|-------|----------|
| `Plex Error: unauthorized` | Check Plex token is valid |
| `TMDb Error: Invalid API key` | Verify TMDb API key |
| `Trakt Error: Invalid client_id` | Reauthorize Trakt connection |
| `Collection has 0 items` | Check minimum_items setting |
| `File not found` | Verify file paths in config |

---

## Changelog

### [Unreleased]
- Initial repository setup
- Movie genre collections (80+ genres)
- Studio collections (10 studios)
- Director collections (8 directors)
- Seasonal collections (Christmas, Halloween)
- Letterboxd community lists
- Award collections (Oscars)

### Future Plans

- [ ] TV Show collections
- [ ] Overlay configurations
- [ ] Playlist files
- [ ] Expanded award collections
- [ ] Custom overlay designs
- [ ] Actor-based collections
- [ ] Decade-based collections

---

## Credits & Acknowledgments

### Resources

- **[Kometa](https://kometa.wiki/)** - The amazing tool that makes this possible
- **[ThePosterDB](https://theposterdb.com/)** - High-quality poster artwork
- **[Trakt](https://trakt.tv/)** - List management and tracking
- **[Letterboxd](https://letterboxd.com/)** - Community-curated lists
- **[MDBList](https://mdblist.com/)** - Additional list resources

### Community

Special thanks to:

- The Kometa development team and community
- ThePosterDB contributors for amazing artwork
- List curators on Trakt and Letterboxd
- Everyone sharing their configs and templates

### Contributing

This repository is primarily for personal use and changelog tracking, but suggestions and improvements are welcome!

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with your changes

---

## License

This configuration is provided as-is for personal use. Feel free to fork and modify for your own setup.

**Note**: This repository contains configuration files only. You must install [Kometa](https://github.com/Kometa-Team/Kometa) separately.

---

## Support

- **Kometa Documentation**: https://kometa.wiki/
- **Kometa Discord**: https://kometa.wiki/en/latest/discord/
- **Kometa GitHub**: https://github.com/Kometa-Team/Kometa

---

*Last Updated: 2025*
