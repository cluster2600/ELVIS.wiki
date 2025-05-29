# Installation

## Prerequisites

- Python 3.9+ (tested up to 3.11)
- Docker (optional, for containerized setup)
- Redis, Prometheus, and Grafana (for monitoring)
- Binance account (for live trading)

## Clone the Repository

```bash
git clone https://github.com/cluster2600/ELVIS.git
cd ELVIS
```

## Set Up a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

- For CoreML or YDF support, see `requirements_coreml.txt` and `requirements_ydf.txt`.

## Environment Variables

Copy the example environment file and update your secrets:

```bash
cp .env.example .env
# Edit .env with your Binance API keys, Redis, Prometheus, etc.
```

## Docker Setup (Optional)

For running all components (Redis, Prometheus, Grafana, ELVIS bot) in containers:

```bash
docker-compose up --build
```

## Database and Model Setup

- Model artifacts are stored in the `/models` directory.
- Example data and configuration files are in `/data` and `/config`.

## Further Configuration

- Edit configuration in `config/` and `trading/config/` as needed.
- For API and web dashboard, see additional docs in `/docs`.

---

For detailed troubleshooting and advanced setup, see the [README](https://github.com/cluster2600/ELVIS/blob/main/README.md) and `/docs` files.