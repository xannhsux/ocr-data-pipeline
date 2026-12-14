# Oil Well Data Pipeline & Map

![Build status placeholder](https://img.shields.io/badge/build-not_configured-lightgrey)
![License placeholder](https://img.shields.io/badge/license-not_specified-lightgrey)
![Version placeholder](https://img.shields.io/badge/version-unreleased-blue)

Extract and OCR oil well completion reports, enrich records through web scraping, and explore structured well data on an interactive map.

## Overview

This project turns semi-structured North Dakota oil well completion PDFs into searchable database records and geographic visualizations. It combines text extraction, OCR, regex parsing, external data enrichment, MySQL storage, and a web map in a Docker Compose workflow.

Recommended GitHub repository name: `oil-well-data-pipeline`.

## Features

- Extract embedded PDF text and apply Tesseract OCR when needed.
- Cache extracted document content and retry selected pages for quality issues.
- Parse well identifiers, operators, coordinates, and stimulation details.
- Normalize and validate extracted fields before database storage.
- Enrich wells with status, type, location, and production information from DrillingEdge.
- Store well and stimulation records in related MySQL tables.
- Serve JSON endpoints through Flask.
- Display wells, metadata, and stimulation records on a Leaflet map.
- Inspect the database using an optional phpMyAdmin service.

## How It Works

1. **Ingest:** Read PDF completion reports from `pdfs/`.
2. **Extract:** Combine embedded text extraction with page-level OCR and cached results.
3. **Parse:** Use regex patterns and normalization rules to extract structured well and stimulation fields.
4. **Store:** Insert or update MySQL records through SQLAlchemy.
5. **Enrich:** Retrieve additional well details from DrillingEdge and update available fields.
6. **Clean:** The combined pipeline removes well records whose API identifiers do not begin with `33-`, its North Dakota filter.
7. **Explore:** Flask exposes the records, and Nginx serves the Leaflet interface and proxies API requests.

Here, a well's **API number** is its industry identifier, separate from the application's HTTP API.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python 3.10 in the container image |
| PDF processing | PyPDF2, pdf2image, Poppler |
| OCR | Tesseract, pytesseract, Pillow |
| Data enrichment | Requests, Beautiful Soup |
| Database | MySQL 8.0, SQLAlchemy, mysql-connector-python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript, Leaflet |
| Web server | Nginx |
| Database inspection | phpMyAdmin |
| Deployment | Docker Compose |

## Prerequisites

- Docker with Docker Compose.
- PDF completion reports in the expected format. The checkout includes sample PDFs under `pdfs/`.
- Internet access for initial image/dependency downloads, web enrichment, and external map resources.
- Available host ports `8080`, `8081` for optional phpMyAdmin, and `3307` for MySQL.

The Dockerfile installs Tesseract and Poppler utilities, so a separate host OCR installation is not required for the container workflow.

## Installation

Replace `<repository-url>` with the repository's clone URL:

```bash
git clone <repository-url> oil-well-data-pipeline
cd oil-well-data-pipeline
```

Prepare the mounted directories:

```bash
mkdir -p pdfs ocr_cache sql
```

Add your completion-report PDFs to `pdfs/`, then start MySQL:

```bash
docker compose up -d mysql
```

Wait for MySQL to finish initializing before running the pipeline. You can inspect startup logs with:

```bash
docker compose logs -f mysql
```

Press Ctrl+C to stop following logs; the service continues running.

Build and run the combined extraction, enrichment, and cleanup pipeline:

```bash
docker compose run --build --rm data_pipeline
```

Start the API and web map:

```bash
docker compose up --build -d backend nginx
```

Open [http://localhost:8080](http://localhost:8080).

The supplied Compose file defines a single `data_pipeline` service. It does not define separate `pdf_parser` or `web_scraper` services; use the commands below to run those components individually.

## Configuration

The database helper reads:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DB_HOST` | `mysql` | Database hostname |
| `DB_PORT` | `3306` | Database port inside the Compose network |
| `DB_USER` | `oil_user` | Application database user |
| `DB_PASSWORD` | Development value in Compose | Database password |
| `DB_NAME` | `oil_wells` | Database name |
| `FLASK_PORT` | `5000` | Backend listening port |

MySQL is exposed on host port `3307`; containers connect to `mysql:3306`.

Database credentials are currently literal values in `docker-compose.yml`. Update the corresponding database and application service settings together when changing them. A `.env` file alone does not override those literals without adding Compose variable interpolation.

OCR-related settings include `POPPLER_PATH`, `TESSERACT_CMD`, and `OCR_MANIFEST`. The parser defaults to `ocr_targets.json` for optional page-targeting metadata when available.

## Usage

### Run the Complete Pipeline

```bash
docker compose run --rm data_pipeline
```

The combined runner reads PDFs directly under `pdfs/`, enriches stored wells, and performs the North Dakota identifier cleanup. Use it with a dataset intended for that filter, since cleanup deletes nonmatching well records and their related stimulation records.

### Parse PDFs Without Web Enrichment

```bash
docker compose run --rm data_pipeline python src/pdf_parser.py /app/pdfs --cache-dir /app/ocr_cache
```

The standalone parser searches subdirectories for PDFs.

Force fresh OCR extraction instead of reusing cached results:

```bash
docker compose run --rm data_pipeline python src/pdf_parser.py /app/pdfs --cache-dir /app/ocr_cache --rebuild-cache
```

### Enrich Existing Records

```bash
docker compose run --rm data_pipeline python src/enrich_wells.py --limit 5
```

To target one well, replace the identifier with a value from your database:

```bash
docker compose run --rm data_pipeline python src/enrich_wells.py --api 33-000-00000 --force
```

Web enrichment depends on the source website's availability and HTML structure. Missing or failed lookups can leave fields unpopulated.

### Inspect the Database

```bash
docker compose up -d phpmyadmin
```

Open [http://localhost:8081](http://localhost:8081). The supplied Compose configuration sets the database connection details.

## API Examples

### Health Response

```bash
curl http://localhost:8080/api/health
```

The endpoint returns an application status response; it does not verify database connectivity.

### List Wells

```bash
curl http://localhost:8080/api/wells
```

The response includes identifiers, operators, coordinates, enrichment fields, and nested stimulation records.

### Retrieve a Well

Replace the placeholder identifier with a stored API number:

```bash
curl http://localhost:8080/api/wells/33-000-00000
```

Unknown identifiers return HTTP `404`.

## Project Structure

| Path | Purpose |
| --- | --- |
| `src/process_all.py` | Combined parsing, enrichment, and cleanup runner |
| `src/pdf_parser.py` | Text extraction, OCR caching, parsing, validation, and database updates |
| `src/web_scraper.py` | DrillingEdge retrieval and field extraction |
| `src/enrich_wells.py` | Enrichment CLI with limit and identifier filters |
| `src/db_utils.py` | Database configuration and well/stimulation models |
| `src/webapp/app.py` | Flask API |
| `web/frontend/` | Leaflet map, styles, and client-side rendering |
| `nginx/default.conf` | Static hosting and API proxy configuration |
| `pdfs/` | Input completion reports |
| `ocr_cache/` | Generated text/OCR cache |
| `docker-compose.yml` | MySQL, pipeline, backend, Nginx, and phpMyAdmin services |
| `Dockerfile` | Shared Python image with OCR utilities |
| `test_scraper_html.py` | HTML parsing diagnostic script |
| `test_scraper_live.py` | Live database and website diagnostic script |

## Additional Analysis

`src/text_embeddings.py` contains an auxiliary well-text analysis workflow using bag-of-words and Word2Vec bag-of-centroids representations. It is separate from the map pipeline and requires Gensim and scikit-learn, which are not included in the current `requirements.txt`.

Demo enrichment scripts are also included. Treat their outputs separately from records retrieved by the production scraper.

## Development Commands

View service logs:

```bash
docker compose logs -f backend nginx
```

Run the HTML parsing diagnostic without contacting the live website:

```bash
docker compose run --rm -v "$(pwd)/test_scraper_html.py:/app/test_scraper_html.py:ro" data_pipeline python test_scraper_html.py
```

This diagnostic prints extracted values; it is not a comprehensive assertion-based test suite.

Stop the services:

```bash
docker compose down
```

The named MySQL volume and bind-mounted PDFs/OCR cache remain after shutdown.

## Limitations

- Extraction accuracy depends on PDF layout, scan quality, and OCR output.
- The combined runner is specific to North Dakota API identifiers and deletes records outside its filter.
- Web scraping can fail when the source site changes, limits requests, or lacks a matching well.
- The well-list endpoint returns all records without pagination, and the frontend is intended for modest datasets.
- Authentication, per-user access controls, and production web-server hardening are not implemented.
- Dependencies are unpinned, and the supplied scraper diagnostics do not establish full pipeline correctness or performance.
- The full Docker workflow was not executed as part of this README update.

## License

No license file is included. Add a `LICENSE` file and update the license badge once a license has been selected.
