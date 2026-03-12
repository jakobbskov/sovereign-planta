# Deployment

## Overview

Sovereign Planta is deployed as a self-hosted web application with a separated frontend, backend, and file-based data layer.

The deployment is intentionally simple and operationally transparent.

## Runtime layout

### Public domain

The application is exposed at:

`https://plants.innosocia.dk`

### Frontend

The frontend is served from:

`/var/www/sovereign-planta/`

This directory contains the static web assets, typically including:

- `index.html`
- `app.js`
- `style.css`

### Backend

The backend application is located at:

`/opt/sovereign-planta-api/app.py`

The backend is run as a systemd-managed service:

`sovereign-planta-api.service`

### Data directory

Application data is stored in:

`/var/www/sovereign-planta/data/`

This directory should be included in backup routines, but should not be committed to Git.

## Reverse proxy

Sovereign Planta is published through a reverse proxy that routes the public domain to the appropriate frontend and backend components.

The reverse proxy is part of the broader platform setup and is responsible for public HTTP(S) access.

## Operational assumptions

This deployment assumes:

- a self-hosted Linux environment
- static frontend serving
- a Python backend
- systemd for backend service management
- reverse proxy handling for public routing
- file-based persistent storage

## Service management

Typical operational tasks include:

- starting the backend service
- stopping the backend service
- restarting the backend service after changes
- checking backend service status
- reviewing service logs

Example commands:

    sudo systemctl status sovereign-planta-api.service
    sudo systemctl restart sovereign-planta-api.service
    journalctl -u sovereign-planta-api.service -n 100 --no-pager

## Deployment workflow

A typical update workflow is:

1. update frontend files in `/var/www/sovereign-planta/`
2. update backend code in `/opt/sovereign-planta-api/`
3. restart the backend service if backend code changed
4. verify application behavior in the browser
5. verify logs if something fails

## Backup considerations

The following should be considered critical for backup:

- application source code
- deployment documentation
- data directory contents
- relevant service definitions
- reverse proxy configuration related to the app

## Repository boundary

The Git repository should contain:

- source code
- documentation
- non-sensitive configuration examples

The Git repository should not contain:

- live production data
- secrets
- certificates
- environment-specific private configuration
- system-generated runtime state

## Future improvement areas

Possible future improvements include:

- a reproducible deployment script
- environment example files
- backup/restore scripts
- health check documentation
- automated validation of deployment state
