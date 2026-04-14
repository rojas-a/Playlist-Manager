# Playlist Manager

A Flask REST API for managing a music catalog and playlist. Songs are stored in a SQLite database, and the playlist is managed in-memory.

## Project Structure

```
playlist/
├── app.py                  # Flask application and route definitions
├── Dockerfile              # Container image definition
├── entrypoint.sh           # Docker container startup script
├── run_docker.sh           # Helper script to build and run the container
├── setup_venv.sh           # Helper script to set up a local virtual environment
├── smoketest.sh            # End-to-end smoke tests against the running API
├── requirements.txt        # Python dependencies
├── sql/
│   ├── create_db.sh        # Script to initialize the SQLite database
│   └── create_song_table.sql
├── music_collection/
│   ├── models/
│   │   ├── song_model.py   # Song catalog logic (CRUD + random selection)
│   │   └── playlist_model.py # In-memory playlist logic
│   └── utils/
│       └── sql_utils.py    # Database connection utilities
└── tests/
    ├── test_song_model.py
    ├── test_playlist_model.py
    └── test_random_utils.py
```

## Setup

### Option 1: Docker (recommended)

```bash
./run_docker.sh
```

This builds the Docker image, initializes the database, and starts the container on port `5000`.

### Option 2: Local virtual environment

```bash
./setup_venv.sh
```

After setup, activate the environment and run:

```bash
flask run
```

### Environment variables

Copy `.env` and fill in any required values before running:

```
DB_PATH=./db/playlist.db
```

## Running tests

```bash
pytest tests/
```

To run the smoke tests against a live server:

```bash
./smoketest.sh
```

## API Reference

All endpoints are prefixed with `/api`.

### Health

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Service health check |
| GET | `/api/db-check` | Database connectivity check |

### Song Catalog

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/create-song` | Add a song to the catalog |
| DELETE | `/api/clear-catalog` | Delete all songs from the catalog |
| DELETE | `/api/delete-song/<song_id>` | Soft-delete a song by ID |
| GET | `/api/get-all-songs-from-catalog` | List all songs (optionally sorted by play count) |
| GET | `/api/get-song-from-catalog-by-id/<song_id>` | Get a song by ID |
| GET | `/api/get-song-from-catalog-by-compound-key` | Get a song by artist, title, and year |
| GET | `/api/get-random-song` | Get a random song from the catalog |

#### Create a song — request body

```json
{
  "artist": "Radiohead",
  "title": "Karma Police",
  "year": 1997,
  "genre": "Alternative",
  "duration": 264
}
```

#### Get all songs — query parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `sort_by_play_count` | bool | `false` | Sort results by play count descending |

### Playlist

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/add-song-to-playlist` | Add a song to the playlist |
| DELETE | `/api/remove-song-from-playlist` | Remove a song by compound key |
| DELETE | `/api/remove-song-from-playlist-by-track-number/<track_number>` | Remove a song by track number |
| POST | `/api/clear-playlist` | Remove all songs from the playlist |
| GET | `/api/get-all-songs-from-playlist` | List all songs in the playlist |
| GET | `/api/get-song-from-playlist-by-track-number/<track_number>` | Get a song by track number |
| GET | `/api/get-current-song` | Get the currently active song |
| GET | `/api/get-playlist-length-duration` | Get the total number of songs and total duration |

### Playback

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/play-current-song` | Play the current song |
| POST | `/api/play-entire-playlist` | Play all songs from the beginning |
| POST | `/api/play-rest-of-playlist` | Play from the current track to the end |
| POST | `/api/rewind-playlist` | Reset to the first track |
| POST | `/api/go-to-track-number/<track_number>` | Jump to a specific track number |

### Arrange Playlist

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/move-song-to-beginning` | Move a song to position 1 |
| POST | `/api/move-song-to-end` | Move a song to the last position |
| POST | `/api/move-song-to-track-number` | Move a song to a specific position |
| POST | `/api/swap-songs-in-playlist` | Swap two songs by their track numbers |

#### Move song — request body (compound key routes)

```json
{
  "artist": "Radiohead",
  "title": "Karma Police",
  "year": 1997
}
```

#### Move to track number — request body

```json
{
  "artist": "Radiohead",
  "title": "Karma Police",
  "year": 1997,
  "track_number": 3
}
```

#### Swap songs — request body

```json
{
  "track_number_1": 1,
  "track_number_2": 4
}
```

### Leaderboard

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/song-leaderboard` | List all songs sorted by play count |