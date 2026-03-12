# Architecture

## Overview

Sovereign Planta is a lightweight self-hosted web application with a clear separation between frontend, backend, and data storage.

The architecture is intentionally simple, readable, and operationally robust. The goal is not architectural theater, but a maintainable and understandable system.

## Main components

### 1. Frontend

The frontend is served as static files from:

`/var/www/sovereign-planta/`

Typical files include:

- `index.html`
- `app.js`
- `style.css`

The frontend handles the user interface, plant views, grouping, status presentation, and interaction with the backend through API calls.

### 2. Backend

The backend is located at:

`/opt/sovereign-planta-api/app.py`

The backend is responsible for:

- API endpoints
- reading and writing application data
- mediating between frontend and storage
- handling application logic not placed in the frontend

The backend runs as a systemd service:

`sovereign-planta-api.service`

### 3. Data layer

Application data is stored in:

`/var/www/sovereign-planta/data/`

The data layer consists of transparent, file-based storage for the application's objects and configuration, such as:

- plants
- species
- locations
- other application data

A core principle is that the data should be easy to inspect, back up, and restore.

### 4. Reverse proxy

The application is published through a reverse proxy so that the public domain:

`https://plants.innosocia.dk`

routes correctly to frontend and backend components.

The reverse proxy provides public access and keeps deployment aligned with the broader platform structure.

## Logical flow

The overall request flow is:

1. The user opens the frontend in a browser
2. The frontend fetches data or sends actions through the backend
3. The backend reads from or writes to the data directory
4. The frontend updates the displayed state

## Architecture principles

- clear separation of layers
- low operational complexity
- self-hosted deployment
- explainable logic
- readable file locations
- easy backup and restore

## Operational note

Sovereign Planta is part of a broader Sovereign portfolio of self-hosted tools and should be documented using the same principles as the other applications:

- explicit file paths
- explicit services
- explicit data separation
- no secrets in the repository
