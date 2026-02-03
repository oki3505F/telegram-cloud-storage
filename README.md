# 🚀 Telegram Cloud Storage (Teldrive Edition)

[![ClawHub](https://img.shields.io/badge/ClawHub-v1.8.2-orange)](https://www.clawhub.ai/oki3505F/telegram-cloud-storage)
[![GitHub License](https://img.shields.io/github/license/oki3505F/telegram-cloud-storage)](LICENSE)

A high-performance, unlimited cloud storage solution using Telegram as a backend. Powered by the [Teldrive](https://github.com/tgdrive/teldrive) engine.

## ✨ Features
- **Unlimited Capacity**: Leverages Telegram's cloud for file storage.
- **Blazing Speed**: Written in Go, optimized for multi-threaded transfers.
- **Modern UI**: Full web interface for easy file management.
- **REST API**: Robust API for integration with other tools.
- **AI-Native**: Includes a custom Python client for AI agent programmatic access.
- **Private & Secure**: All metadata is stored in your local PostgreSQL database.

## 🛠 Prerequisites
- **PostgreSQL 17+**: Required for metadata indexing.
- **pgroonga**: Postgres extension for high-speed file search.
- **Telegram API Credentials**: App ID and Hash from [my.telegram.org](https://my.telegram.org).

## 🚀 Quick Start

### 1. Database Initialization
Ensure PostgreSQL is running and initialize the database:
```bash
psql -U your_user -d postgres -c "CREATE DATABASE teldrive;"
psql -U your_user -d teldrive -c "CREATE EXTENSION IF NOT EXISTS pgroonga;"
```

### 2. Install Teldrive Binary
Use the provided installer script to download the latest stable binary:
```bash
./scripts/install_binary.sh
```

### 3. Configuration
Run the setup script to punch in your API keys and database info:
```bash
./scripts/setup.sh
```

### 4. Launch
Start the server in background mode:
```bash
./scripts/manage.sh start
```
Access the dashboard at `http://localhost:8080`.

## 🤖 Programmatic Access
Use the included `scripts/client.py` for AI agent or CLI-based operations.

```bash
export TELDRIVE_TOKEN="your_jwt_token"
export TELDRIVE_SESSION_HASH="your_session_hash"

# List files
python3 scripts/client.py list /

# Upload
python3 scripts/client.py upload local_file.txt /remote/path
```

## 📜 Credits & License
- Core engine by [tgdrive/teldrive](https://github.com/tgdrive/teldrive).
- OpenClaw Skill wrapper by [oki3505F](https://github.com/oki3505F).

Licensed under the [MIT License](LICENSE).
