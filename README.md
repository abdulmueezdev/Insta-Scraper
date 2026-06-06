# EduIG-Pipeline

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-159%20passing-brightgreen)]()
[![Coverage](https://img.shields.io/badge/Coverage-83%25-brightgreen)]()

Authenticated Instagram data extraction and visualization platform for academic research. Extracts exact (unrounded) follower counts, post engagement metrics, and provides a local PWA dashboard.

## Key Features
- **Cookie-based authentication** (bypasses bot detection)
- **Exact real-time metrics** (no rounding like "1.2k")
- **Post extraction** with likes, comments, timestamps, hashtags
- **Local Flask dashboard** with PWA support
- **CSV/JSON export** for analysis
- **PII stripping** and compliance reporting
- **159 tests**, 83%+ coverage

## Screenshots

### Overview Page
![Overview Page](docs/screenshots/overview_page.png)

### Profile Detail with Post Grid
![Profile Detail](docs/screenshots/profile_detail.png)

### Profiles List Page
![Profiles List](docs/screenshots/profiles_list.png)

## Installation

Ensure you have **Python 3.11+** installed.

```bash
# Clone the repository
git clone https://github.com/abdulmueezdev/Insta-Scraper.git
cd Insta-Scraper

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install the core pipeline dependencies
pip install -r EduIG-Pipeline/requirements.txt

# Install Playwright browser binaries
playwright install chromium
```

## Usage

```bash
# Extract cookies (run once per week)
python EduIG-Pipeline/src/auth/cookie_extractor.py

# Run extraction
python EduIG-Pipeline/run.py --authenticated --config EduIG-Pipeline/config/settings.yaml

# Launch dashboard
make dashboard
```

## Architecture
The pipeline is designed with a dual-engine architecture:
- **BrowserWorker**: Extracts data from public, unauthenticated profiles via DOM/JSON parsing.
- **APIWorker**: Utilizes the official Graph API (`httpx`) for consented targets when an OAuth token is provided.

Data flows through a `ComplianceEngine` that strips PII before being committed atomically to an SQLite database, making it immediately available for the dashboard or CSV export.

## Data Model

### Profile
- `username` (Primary Key)
- `followers` (Exact Count)
- `following` (Exact Count)
- `engagement_rate`
- `last_updated`
- `status`

### Post
- `post_id` (Primary Key)
- `profile_username` (Foreign Key)
- `likes`
- `comments`
- `caption`
- `timestamp`

## Testing

```bash
make all    # Run full suite
make test   # Unit tests
make lint   # Type checking + formatting
```

## Security
- `.env` is gitignored (do not commit credentials)
- Session cookies are strictly maintained locally
- PII (Personally Identifiable Information) automatically stripped
- Rate limiting built-in

## License
MIT License — Academic Research Use

## Contact
[Abdul Mueez on GitHub](https://github.com/abdulmueezdev)
