# Sovereign Planta

Sovereign Planta is a local-first web application for plant care and home plant maintenance.

The application is designed to be simple, robust, and self-hosted. It is meant to work without advertising, tracking, or unnecessary cloud dependency. The goal is not to be artificially “smart,” but to be a calm, reliable, and understandable tool.

## Purpose

Sovereign Planta helps the user:

- keep track of plants
- register locations and species
- monitor watering needs
- maintain a clear overview of plant status
- use a self-hosted solution with readable and controllable logic

## Design principles

- local-first
- self-hosted
- no tracking
- simple and readable architecture
- practical rather than bloated
- transparent file and data structures

## Operational overview

**Domain:** `https://plants.innosocia.dk`  
**Frontend:** `/var/www/sovereign-planta/`  
**Backend:** `/opt/sovereign-planta-api/app.py`  
**Data:** `/var/www/sovereign-planta/data/`  
**Service:** `sovereign-planta-api.service`

## Architecture

Sovereign Planta consists of:

### Frontend

A lightweight web frontend served from:

`/var/www/sovereign-planta/`

Typical contents:

- `index.html`
- `app.js`
- `style.css`

### Backend

A separate backend layer located at:

`/opt/sovereign-planta-api/app.py`

The backend handles API calls and logic between the frontend and the data files.

### Data

Application data is stored in:

`/var/www/sovereign-planta/data/`

This is where plant, species, location, and related application data are stored.

### Reverse proxy

The application is published through a reverse proxy so the public domain routes correctly to frontend and backend components.

## Features

The current version supports, among other things:

- plant listing and overview
- grouping and status presentation
- plant creation and updates
- mapping between plant, species, and location
- watering status evaluation
- room-based organization
- overview sections for “needs water” and “soon”

## Repository scope

This repository is intended to document:

- application code
- architecture
- deployment
- data model
- version history

Production data, secrets, certificates, and environment-specific files must not be stored in the repository.

## Documentation

Additional documentation is stored in `docs/`:

- `docs/architecture.md`
- `docs/deployment.md`
- `docs/data-model.md`

## Status

Sovereign Planta is under active development as part of the Sovereign family of self-hosted tools.

The goal is stable, simple, and explainable software for everyday use.
