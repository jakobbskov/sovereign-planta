# Data model

## Overview

Sovereign Planta uses a simple file-based data model intended to be readable, inspectable, and easy to back up.

The goal is not a hidden or overengineered persistence layer, but transparent application data that can be understood without reverse-engineering the whole system.

## Data location

Application data is stored in:

`/var/www/sovereign-planta/data/`

This directory contains the persistent application data used by the frontend and backend.

## Core entity types

The application is built around a small set of core entity types.

### Plants

A plant record represents an individual plant tracked by the application.

Typical plant-related fields may include:

- unique identifier
- display name
- linked species
- linked location
- watering interval or care interval
- last action date
- status-related values

Plants are the primary objects shown in the user interface.

### Species

A species record represents a reusable plant type or classification.

Typical species-related fields may include:

- unique identifier
- species name
- default watering interval
- descriptive metadata
- optional care-related defaults

Species allow multiple plants to share baseline care settings.

### Locations

A location record represents a room, area, or placement context.

Typical location-related fields may include:

- unique identifier
- location name
- optional grouping or sorting metadata

Locations are used to group plants and support room-based overview.

### Derived status data

Some data shown in the application is derived rather than permanently stored as an independent primary object.

Examples include:

- needs water
- soon
- grouped room status
- display ordering
- calculated care state

These values may be generated from stored records and business rules rather than persisted separately.

## Data principles

The data model follows these principles:

- file-based storage
- human-readable structure
- low complexity
- explicit relationships
- easy backup and restore
- limited hidden state

## Relationships

The core logical relationships are:

- a plant belongs to one species or references a species profile
- a plant belongs to one location or references a location
- a species can be used by multiple plants
- a location can contain multiple plants

This creates a simple and understandable relational structure without requiring a full database server.

## Operational considerations

Because the application uses file-based persistence, the following matter operationally:

- write operations should be predictable
- backups should include the full data directory
- manual inspection should remain possible
- schema changes should be documented clearly

## Repository boundary

Live production data should not be committed to the Git repository.

The repository may contain:

- schema examples
- sanitized sample data
- documentation of entity types
- migration notes if the structure changes

The repository should not contain:

- personal live data
- unreviewed data exports
- environment-specific runtime data

## Future documentation improvements

This document can later be expanded with:

- exact file names
- exact JSON structures
- field-by-field schema definitions
- sample sanitized records
- migration/version notes
