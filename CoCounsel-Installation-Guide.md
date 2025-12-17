# 📦 CoCounsel Installation Guide

Complete step-by-step instructions for installing and setting up the CoCounsel Legal Research Agent.

---

## Table of Contents

1. [[System Requirements](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#system-requirements)](#system-requirements)
2. [[Installation Methods](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#installation-methods)](#installation-methods)
3. [[Database Setup](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#database-setup)](#database-setup)
4. [[Configuration](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#configuration)](#configuration)
5. [[Verification](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#verification)](#verification)
6. [[Troubleshooting](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#troubleshooting)](#troubleshooting)

---

## System Requirements

### Minimum Requirements

- **OS**: Linux, macOS, or Windows 10+
- **Python**: 3.10 or higher
- **RAM**: 8GB minimum, 16GB recommended
- **Disk Space**: 10GB free space
- **PostgreSQL**: 13 or higher
- **Internet**: Required for API calls

### Required Accounts/Keys

- **Anthropic API Key** (required): https://console.anthropic.com/
- **LangSmith API Key** (optional but recommended): https://smith.langchain.com/
- **OpenAI API Key** (optional, for embeddings): https://platform.openai.com/

---

## Installation Methods

Choose one of the following installation methods:

- [[Method 1: Local Installation (Development)](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#method-1-local-installation-development)](#method-1-local-installation-development)
- [[Method 2: Docker Installation (Recommended)](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#method-2-docker-installation-recommended)](#method-2-docker-installation-recommended)
- [[Method 3: Production Installation](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#method-3-production-installation)](#method-3-production-installation)

---

## Method 1: Local Installation (Development)

### Step 1: Install System Dependencies

#### On Ubuntu/Debian:

```bash
# Update package list
sudo apt update

# Install Python 3.10+ and development tools
sudo apt install -y python3.10 python3.10-venv python3-pip

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install build essentials
sudo apt install -y build-essential libpq-dev
```

#### On macOS:

```bash
# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python 3.10+
brew install python@3.11

# Install PostgreSQL
brew install postgresql@15
brew services start postgresql@15
```

#### On Windows:

1. **Install Python 3.10+**:
   - Download from: https://www.python.org/downloads/
   - ☑️ Check "Add Python to PATH" during installation
   - Verify: `python --version`

2. **Install PostgreSQL**:
   - Download from: https://www.postgresql.org/download/windows/
   - Use installer with default settings
   - Remember your postgres password!

3. **Install Build Tools**:
   - Download Visual Studio Build Tools: https://visualstudio.microsoft.com/downloads/
   - Install "Desktop development with C++"

### Step 2: Clone/Extract Project

```bash
# If from GitHub
git clone https://github.com/YOUR_USERNAME/cocounsel-langsmith.git
cd cocounsel-langsmith

# OR if from tarball
tar -xzf cocounsel-langsmith.tar.gz
cd cocounsel-langsmith
```

### Step 3: Create Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On Linux/macOS:
source venv/bin/activate

# On Windows:
venv\Scripts\activate

# You should see (venv) in your prompt
```

### Step 4: Install Python Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install all dependencies
pip install -r requirements.txt

# Install the package in development mode
pip install -e .

# Verify installation
python -c "import cocounsel; print('✓ Installation successful')"
```

**Expected output:**
```
✓ Installation successful
```

If you get errors, see [[Troubleshooting](https://claude.ai/chat/b3334472-e587-41ed-8e7f-575816926f07#troubleshooting)](#troubleshooting) section.

### Step 5: Install PostgreSQL Extensions

```bash
# Install pgvector extension
# On Ubuntu/Debian:
sudo apt install postgresql-15-pgvector

# On macOS:
brew install pgvector

# On Windows:
# Download pgvector DLL from: https://github.com/pgvector/pgvector/releases
# Copy to PostgreSQL extensions directory
```

---

## Method 2: Docker Installation (Recommended)

This is the **easiest and most reliable** method.

### Step 1: Install Docker

#### On Ubuntu/Debian:

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add your user to docker group
sudo usermod -aG docker $USER

# Log out and back in, then verify
docker --version
```

#### On macOS:

```bash
# Install Docker Desktop
brew install --cask docker

# Or download from: https://www.docker.com/products/docker-desktop

# Start Docker Desktop application
# Verify
docker --version
```

#### On Windows:

1. Download Docker Desktop: https://www.docker.com/products/docker-desktop
2. Run installer
3. Restart computer
4. Start Docker Desktop
5. Verify: `docker --version`

### Step 2: Install Docker Compose

Docker Compose is included with Docker Desktop. For Linux:

```bash
# Install Docker Compose
sudo apt install docker-compose-plugin

# Verify
docker compose version
```

### Step 3: Extract/Clone Project

```bash
# From tarball
tar -xzf cocounsel-langsmith.tar.gz
cd cocounsel-langsmith

# OR from GitHub
git clone https://github.com/YOUR_USERNAME/cocounsel-langsmith.git
cd cocounsel-langsmith
```

### Step 4: Configure Environment

```bash
# Copy environment template
cp .env.example .env

# Edit with your API keys
nano .env  # or use your preferred editor
```

**Edit `.env` file:**
```bash
# Required
ANTHROPIC_API_KEY=sk-ant-your-key-here

# Optional but recommended
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=lsv2_your-key-here
LANGCHAIN_PROJECT=cocounsel-production

# Optional (for embeddings)
OPENAI_API_KEY=sk-your-openai-key

# Database (auto-configured in docker-compose)
DATABASE_PASSWORD=cocounsel_secure_password
```

### Step 5: Start All Services

```bash
# Start all services (API, PostgreSQL, Redis, monitoring)
docker compose up -d

# View logs
docker compose logs -f

# Check status
docker compose ps
```

**Expected output:**
```
NAME                    COMMAND                  SERVICE    STATUS
cocounsel_api           "uvicorn cocounsel.a…"   api        running
cocounsel_db            "docker-entrypoint.s…"   postgres   running
cocounsel_redis         "docker-entrypoint.s…"   redis      running
cocounsel_prometheus    "/bin/prometheus --c…"   prometheus running
cocounsel_grafana       "/run.sh"                grafana    running
```

### Step 6: Initialize Database

```bash
# Run database setup script inside container
docker compose exec api python scripts/setup_database.py

# Load mock data (optional, for testing)
docker compose exec api python scripts/seed_mock_data.py
```

### Step 7: Verify Installation

```bash
# Health check
curl http://localhost:8000/health

# Expected response:
# {"status": "healthy"}

# Test API
curl -X POST http://localhost:8000/api/v1/research \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the elements of breach of contract?",
    "jurisdiction": "federal",
    "user_id": "test_user"
  }'
```

**Success!** You now have CoCounsel running in Docker! 🎉

---

## Method 3: Production Installation

For production deployment on a server.

### Step 1: Server Setup

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essentials
sudo apt install -y \
    python3.11 \
    python3.11-venv \
    postgresql-15 \
    postgresql-15-pgvector \
    redis-server \
    nginx \
    certbot \
    python3-certbot-nginx \
    git \
    build-essential \
    libpq-dev
```

### Step 2: Create System User

```bash
# Create cocounsel user
sudo useradd -m -s /bin/bash cocounsel
sudo su - cocounsel
```

### Step 3: Clone and Install

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/cocounsel-langsmith.git
cd cocounsel-langsmith

# Create virtual environment
python3.11 -m venv venv
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
pip install gunicorn
pip install -e .
```

### Step 4: Configure PostgreSQL

```bash
# Create database and user
sudo -u postgres psql << EOF
CREATE DATABASE cocounsel_prod;
CREATE USER cocounsel_user WITH PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE cocounsel_prod TO cocounsel_user;
\c cocounsel_prod
CREATE EXTENSION vector;
EOF
```

### Step 5: Configure Environment

```bash
# Create .env file
cat > .env << EOF
ANTHROPIC_API_KEY=sk-ant-your-production-key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=lsv2_your-production-key
LANGCHAIN_PROJECT=cocounsel-production
DATABASE_URL=postgresql://cocounsel_user:your_secure_password@localhost:5432/cocounsel_prod
REDIS_URL=redis://localhost:6379/0
ENVIRONMENT=production
LOG_LEVEL=INFO
EOF

# Secure the file
chmod 600 .env
```

### Step 6: Initialize Database

```bash
# Run migrations
python scripts/setup_database.py
```

### Step 7: Create Systemd Service

```bash
# Exit cocounsel user
exit

# Create service file
sudo nano /etc/systemd/system/cocounsel.service
```

**Add this content:**
```ini
[Unit]
Description=CoCounsel Legal Research Agent
After=network.target postgresql.service redis.service

[Service]
Type=exec
User=cocounsel
Group=cocounsel
WorkingDirectory=/home/cocounsel/cocounsel-langsmith
Environment="PATH=/home/cocounsel/cocounsel-langsmith/venv/bin"
EnvironmentFile=/home/cocounsel/cocounsel-langsmith/.env
ExecStart=/home/cocounsel/cocounsel-langsmith/venv/bin/gunicorn \
    -w 4 \
    -k uvicorn.workers.UvicornWorker \
    -b 0.0.0.0:8000 \
    cocounsel.api:app
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Step 8: Configure Nginx

```bash
# Create nginx config
sudo nano /etc/nginx/sites-available/cocounsel
```

**Add this content:**
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/cocounsel /etc/nginx/sites-enabled/

# Test nginx config
sudo nginx -t

# Restart nginx
sudo systemctl restart nginx
```

### Step 9: Setup SSL (Optional but Recommended)

```bash
# Get SSL certificate
sudo certbot --nginx -d your-domain.com

# Certbot will automatically configure SSL
```

### Step 10: Start Service

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable service (start on boot)
sudo systemctl enable cocounsel

# Start service
sudo systemctl start cocounsel

# Check status
sudo systemctl status cocounsel

# View logs
sudo journalctl -u cocounsel -f
```

---

## Database Setup

### Manual Database Creation

If you need to create the database manually:

```bash
# Connect to PostgreSQL
psql -U postgres

# Run these commands
CREATE DATABASE cocounsel_db;
CREATE USER cocounsel_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE cocounsel_db TO cocounsel_user;
\c cocounsel_db
CREATE EXTENSION vector;
\q
```

### Run Migrations

```bash
# Activate virtual environment
source venv/bin/activate

# Run setup script
python scripts/setup_database.py

# Verify tables were created
psql -U cocounsel_user -d cocounsel_db -c "\dt"
```

**Expected output:**
```
                    List of relations
 Schema |           Name           | Type  |     Owner      
--------+--------------------------+-------+----------------
 public | audit_log                | table | cocounsel_user
 public | case_knowledge_base      | table | cocounsel_user
 public | expert_review_queue      | table | cocounsel_user
 public | learning_examples        | table | cocounsel_user
 public | research_patterns        | table | cocounsel_user
 public | user_preferences         | table | cocounsel_user
 public | user_research_history    | table | cocounsel_user
```

### Load Test Data

```bash
# Load mock data for testing
python scripts/seed_mock_data.py

# Verify data
psql -U cocounsel_user -d cocounsel_db -c "SELECT COUNT(*) FROM case_knowledge_base;"
```

---

## Configuration

### Environment Variables

**Required:**
```bash
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

**Recommended:**
```bash
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=lsv2_your-key-here
LANGCHAIN_PROJECT=cocounsel-production
DATABASE_URL=postgresql://user:pass@localhost:5432/cocounsel_db
```

**Optional:**
```bash
OPENAI_API_KEY=sk-your-openai-key  # For embeddings
WESTLAW_API_KEY=your-westlaw-key   # For legal search
LEXISNEXIS_API_KEY=your-lexis-key  # For legal search
REDIS_URL=redis://localhost:6379/0 # For caching
MAX_RETRIES=2
QUALITY_THRESHOLD=75
LOG_LEVEL=INFO
```

### Model Configuration

Edit `config/model_config.yaml` to customize model selection:

```yaml
models:
  issue_spotter:
    default: claude-sonnet-4-20250514
    temperature: 0.3
    max_tokens: 3000
  
  synthesis:
    simple: claude-sonnet-4-20250514
    complex: claude-opus-4-20250514
    temperature: 0.3
    max_tokens: 8000
```

---

## Verification

### Test Installation

```bash
# Test Python import
python -c "from cocounsel import CoCounselAgent; print('✓ Import successful')"

# Test database connection
python -c "from cocounsel.models.database import engine; engine.connect(); print('✓ Database connected')"

# Run example
python examples/usage.py
```

### Test API (if running)

```bash
# Health check
curl http://localhost:8000/health

# API documentation
open http://localhost:8000/docs  # Or visit in browser

# Test research endpoint
curl -X POST http://localhost:8000/api/v1/research \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the remedies for breach of contract?",
    "jurisdiction": "federal",
    "practice_area": "contract",
    "user_id": "test_user"
  }'
```

### Check LangSmith Tracing

If you configured LangSmith:

1. Visit https://smith.langchain.com
2. Select your project
3. View recent traces
4. Verify agents are being tracked

---

## Troubleshooting

### Common Issues

#### Issue: `ModuleNotFoundError: No module named 'cocounsel'`

**Solution:**
```bash
# Make sure virtual environment is activated
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install in development mode
pip install -e .
```

#### Issue: `psycopg2` installation fails

**Solution:**
```bash
# Ubuntu/Debian
sudo apt install libpq-dev python3-dev

# macOS
brew install postgresql

# Then reinstall
pip install psycopg2-binary
```

#### Issue: `pgvector` extension not found

**Solution:**
```bash
# Install pgvector
sudo apt install postgresql-15-pgvector  # Ubuntu
brew install pgvector                    # macOS

# Enable in database
psql -U postgres -d cocounsel_db -c "CREATE EXTENSION vector;"
```

#### Issue: Docker containers won't start

**Solution:**
```bash
# Check logs
docker compose logs

# Restart services
docker compose down
docker compose up -d

# Check for port conflicts
sudo netstat -tulpn | grep 8000
sudo netstat -tulpn | grep 5432
```

#### Issue: API returns 500 errors

**Solution:**
```bash
# Check logs
docker compose logs api  # Docker
sudo journalctl -u cocounsel -f  # Systemd

# Verify environment variables
docker compose exec api env | grep ANTHROPIC_API_KEY

# Test database connection
docker compose exec api python -c "from cocounsel.models.database import engine; engine.connect()"
```

#### Issue: LangSmith tracing not working

**Solution:**
```bash
# Verify environment variables
echo $LANGCHAIN_TRACING_V2
echo $LANGCHAIN_API_KEY

# Check if set in .env
cat .env | grep LANGCHAIN

# Test API key
curl https://api.smith.langchain.com/info \
  -H "x-api-key: $LANGCHAIN_API_KEY"
```

### Getting Help

If you encounter issues not covered here:

1. **Check logs**: Look for error messages in application logs
2. **Search issues**: Check GitHub Issues for similar problems
3. **Ask for help**: Create a new issue with:
   - Operating system and version
   - Python version (`python --version`)
   - Installation method used
   - Complete error message
   - Steps to reproduce

---

## Next Steps

After successful installation:

1. ✅ **Configure API keys** in `.env`
2. ✅ **Run example script** to verify everything works
3. ✅ **Read the documentation** in `docs/` folder
4. ✅ **Customize configuration** in `config/` folder
5. ✅ **Set up monitoring** with LangSmith
6. ✅ **Deploy to production** (if applicable)

---

## Quick Reference

### Start Services (Docker)
```bash
docker compose up -d
```

### Stop Services (Docker)
```bash
docker compose down
```

### View Logs (Docker)
```bash
docker compose logs -f api
```

### Activate Virtual Environment (Local)
```bash
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
```

### Run Tests
```bash
pytest tests/
```

### Update Dependencies
```bash
pip install -r requirements.txt --upgrade
```

---

## Installation Complete! 🎉

You're now ready to use CoCounsel for legal research. Try running the example:

```bash
python examples/usage.py
```

For more information, see:
- **API Documentation**: http://localhost:8000/docs
- **LangSmith Dashboard**: https://smith.langchain.com
- **Project README**: README.md