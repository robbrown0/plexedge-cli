# PlexEdge CLI

A terminal dashboard for monitoring Plex servers behind a WireGuard tunnel and Caddy reverse proxy.

## Files

- plexedge-cli: main executable script
- config.example.json: example configuration file
- .gitignore: keeps private config, tokens, caches, and screenshots out of git

## Install

Copy the script:

    sudo cp plexedge-cli /usr/local/bin/plexedge-cli
    sudo chmod +x /usr/local/bin/plexedge-cli

Create the config directory:

    sudo mkdir -p /etc/plexedge
    sudo chmod 700 /etc/plexedge

Copy the example config:

    sudo cp config.example.json /etc/plexedge/config.json
    sudo chmod 600 /etc/plexedge/config.json

Edit the config for your servers:

    sudo nano /etc/plexedge/config.json

Create the token file:

    sudo nano /etc/plexedge/env

Example token file:

    PLEX_TOKEN="your_plex_token_here"

Lock it down:

    sudo chmod 600 /etc/plexedge/env

## Run

    plexedge-cli

Useful options:

    plexedge-cli --once
    plexedge-cli --live
    plexedge-cli --all
    plexedge-cli --details
    plexedge-cli --show-warnings
    plexedge-cli --show-urls
    plexedge-cli --width 108
    plexedge-cli --refresh 10

## Interactive Keys

- [L]ive View
- [C]LI View
- [R]efresh
- [Q]uit
- [H]elp

## Private Files

Do not commit these:

    /etc/plexedge/config.json
    /etc/plexedge/env
    /var/cache/plexedge/*.json
    screenshots

## Notes

PlexEdge reads private settings from:

    /etc/plexedge/config.json

PlexEdge reads the Plex token from:

    /etc/plexedge/env

You can override the config path with:

    PLEXEDGE_CONFIG=/path/to/config.json plexedge-cli
