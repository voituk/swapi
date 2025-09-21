# SWAPI
## The Star Wars API 

Source code for [swapi.dev](https://swapi.dev)

## Project Overview

SWAPI is a REST API providing comprehensive Star Wars universe data including characters, planets, films, species, vehicles, and starships. The API serves as a read-only resource with search capabilities and pagination.

### Core Features
- RESTful API endpoints for 6 main Star Wars entities
- Search functionality across all resources
- Hyperlinked API responses for easy navigation
- Rate limiting (10,000 requests/day)
- CORS support for web applications
- Custom Wookiee language renderer

## Technology Stack

**Backend Framework:** Django 1.7.4 with Python 2.7.8
**API Framework:** Django REST Framework 3.0.0
**Database:** SQLite (development) / PostgreSQL (production)
**Caching:** Memcached with PyLibMC
**Web Server:** Gunicorn with WhiteNoise for static files
**Containerization:** Docker

### Key Dependencies
- `djangorestframework` - API framework
- `django-cors-headers` - CORS support
- `psycopg2` - PostgreSQL adapter
- `gunicorn` - WSGI HTTP server
- `pylibmc` - Memcached client

## Architecture

### Data Models
- **People** - Characters with attributes like name, height, homeworld
- **Planets** - Worlds with climate, terrain, population data
- **Films** - Movies with title, director, release date
- **Species** - Alien races with classification details
- **Vehicles** - Ground and atmospheric transport
- **Starships** - Space-capable vessels

### API Structure
```
/api/people/     - Characters endpoint
/api/planets/    - Planets endpoint  
/api/films/      - Movies endpoint
/api/species/    - Species endpoint
/api/vehicles/   - Vehicles endpoint
/api/starships/  - Starships endpoint
```

Each endpoint supports:
- `GET /api/{resource}/` - List all with pagination
- `GET /api/{resource}/{id}/` - Retrieve specific item
- `GET /api/{resource}/schema` - JSON schema definition
- Search via `?search=` parameter

### Data Management
- Comprehensive fixtures with complete Star Wars data
- Django migrations for schema management
- Admin interface for data management
- Makefile commands for data loading/dumping

## What happened to swapi.co? 
Unfortunately swapi.co is not maintained anymore. 

## What is swapi.dev? 
An "unofficial" branch of "swapi", supported by @juriy

## Will it be updated?

Original swapi project is built on Python/Django stack that is quite outdated by now.
It would be a great exercise to rewrite it in cloud-native manner, but this requires time and effort. I'm looking into doing that. There's no timelines yet, since "swapi" stopped its existence quite suddenly. Suggestions and help are always welcome!

## How to run it?
The easiest way to run swapi – via docker

```
# Building the image
make docker-build

# Running the container
make docker-run

# Kill the running container
make docker-kill
```

### Alternative: Local Development
```
# Install dependencies
make install

# Setup database and create superuser
make build

# Load Star Wars data
make load_data

# Start development server
make serve
```
