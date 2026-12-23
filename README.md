# Gator 🐊

Gator is a command-line RSS feed aggregator written in Go. It lets you add RSS feeds, follow feeds added by other users, collect their posts into a PostgreSQL database, and browse them right from your terminal.

## Requirements

To run Gator you need:

- **Go** 1.27 or newer – [installation guide](https://go.dev/doc/install)
- **PostgreSQL** 15 or newer – [downloads](https://www.postgresql.org/download/)

Make sure the Postgres server is running before you use the program. On macOS with Homebrew:

```bash
brew install postgresql@15
brew services start postgresql@15
```

## Installation

Install the `gator` CLI with `go install`:

```bash
go install github.com/func0x/gator@latest
```

This compiles the program and places the `gator` binary in `$(go env GOPATH)/bin` (usually `~/go/bin`). Make sure that directory is in your `PATH`:

```bash
export PATH="$PATH:$HOME/go/bin"
```

> `go run .` is only meant for development inside the project folder. Once installed, use the `gator` command directly – it's a compiled, standalone binary.

## Setup

### 1. Create the database

```bash
psql postgres
```

```sql
CREATE DATABASE gator;
\q
```

### 2. Create the config file

Gator reads its configuration from `~/.gatorconfig.json`. Create it with your database connection string:

```json
{
  "db_url": "postgres://USERNAME:PASSWORD@localhost:5432/gator?sslmode=disable"
}
```

Replace `USERNAME` and `PASSWORD` with your Postgres credentials. The `current_user_name` field is added automatically when you register or log in.

### 3. Run the database migrations

The schema is managed with [goose](https://github.com/pressly/goose). Install it and apply the migrations from the project's `sql/schema` directory:

```bash
go install github.com/pressly/goose/v3/cmd/goose@latest

cd sql/schema
goose postgres "postgres://USERNAME:PASSWORD@localhost:5432/gator" up
```

## Usage

```bash
gator <command> [args...]
```

### Users

| Command | Description |
| --- | --- |
| `gator register <name>` | Create a new user and log in as them |
| `gator login <name>` | Switch to an existing user |
| `gator users` | List all users (the current one is marked) |

### Feeds

| Command | Description |
| --- | --- |
| `gator addfeed <name> <url>` | Add a new feed and follow it automatically |
| `gator feeds` | List all feeds and who added them |
| `gator follow <url>` | Follow a feed added by another user |
| `gator unfollow <url>` | Stop following a feed |
| `gator following` | List the feeds you follow |

### Aggregating and browsing posts

| Command | Description |
| --- | --- |
| `gator agg <time_between_reqs>` | Continuously fetch posts from all feeds, e.g. `gator agg 1m` |
| `gator browse [limit]` | Show the newest posts from feeds you follow (default: 2) |

`agg` is a long-running service: leave it running in one terminal window and use `browse` in another. Stop it with `Ctrl+C`. Please don't set the interval too low – you'd be sending a lot of requests to other people's servers.

### Example session

```bash
gator register alice
gator addfeed "Hacker News RSS" "https://hnrss.org/newest"
gator addfeed "Boot.dev Blog" "https://www.wagslane.dev/index.xml"

gator agg 1m        # in a separate terminal
gator browse 10
```

### Development

| Command | Description |
| --- | --- |
| `gator reset` | **Deletes all users** (and, via cascade, all feeds, follows and posts). For development only! |
