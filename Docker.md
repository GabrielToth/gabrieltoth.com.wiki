# Docker Quick Start

## How to Use

### 1. Navigate to the docker directory

```bash
cd docker
```

### 2. Start all services

```bash
docker compose up -d
```

### 3. View logs

```bash
# View all logs
docker compose logs -f

# View app logs
docker compose logs -f app
```

### 4. Check status

```bash
docker compose ps
```

### 5. Access application

- **Frontend**: <http://localhost:3000>

## Useful Commands

### Stop everything

```bash
docker compose down
```

### Stop and remove volumes (WARNING: deletes data)

```bash
docker compose down -v
```

### Rebuild after changes

```bash
docker compose build --no-cache
docker compose up -d
```

### Restart a specific service

```bash
docker compose restart app
```

### View logs for a service

```bash
docker compose logs -f app
docker compose logs -f postgres
```

## Architecture

```
┌─────────────────────────────────────────────┐
│              YOUR LOCAL PC                   │
│  ┌────────────────┐ ┌─────────────────────┐  │
│  │   Postgres     │ │  App (Next.js)       │  │
│  │   :5432        │ │  :3000               │  │
│  └────────────────┘ └─────────────────────┘  │
└─────────────────────────────────────────────┘
```

## Services

| Service | Port | URL |
|---------|------|-----|
| Frontend | 3000 | <http://localhost:3000> |
| Postgres | 5432 | localhost:5432 |

## Environment Variables

Edit `docker/.env` to configure:

```env
POSTGRES_PASSWORD=devpassword
DISCORD_WEBHOOK_URL=your_url_here
DEBUG=true
BASE_URL=http://localhost:3000
```

## Volumes

Data is persisted in Docker volumes:

- `platform-postgres-data` - PostgreSQL data
- `platform-logs` - Application logs

To remove all volumes:

```bash
docker compose down -v
```
