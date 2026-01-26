# Data Engineering Bootcamp

A data engineering project focused on building a scalable data pipeline to ingest, transform, and load NYC taxi data into PostgreSQL.

## Project Structure

```
Data_Engineering_Bootcamp/
├── docker_sql/
│   ├── pipeline/
│   │   ├── ingest_data.py          # Main data ingestion script
│   │   ├── Dockerfile              # Docker image configuration
│   │   ├── docker-compose.yaml      # Multi-container orchestration
│   │   └── requirements.txt         # Python dependencies
│   └── sql/                         # SQL scripts and queries
├── README.md
└── .gitignore
```

## Features

- **Docker Containerization**: Isolated environments for PostgreSQL and data ingestion
- **CLI Interface**: Click-based command-line arguments for flexible configuration
- **Data Ingestion**: Load NYC taxi data from GitHub releases
- **Database Integration**: SQLAlchemy ORM for PostgreSQL operations
- **Chunked Processing**: Memory-efficient processing of large datasets

## Prerequisites

- Docker & Docker Compose
- Python 3.8+
- Git

## Quick Start

### 1. Start Services

```bash
cd docker_sql/pipeline
docker-compose up -d
```

This starts:
- PostgreSQL database on port 5432
- pgAdmin on port 8085

### 2. Run Data Ingestion

```bash
docker-compose up taxi_ingest
```

Or manually:

```bash
docker-compose exec taxi_ingest python ingest_data.py \
  --pg_user=root \
  --pg_pass=root \
  --pg_host=pgdatabase \
  --pg_port=5432 \
  --pg_db=ny_taxi \
  --target-table=yellow_taxi_data
```

### 3. Access pgAdmin

Open browser to `http://localhost:8085`
- Email: `admin@admin.com`
- Password: `root`

## Configuration

The `ingest_data.py` script accepts the following CLI options:

- `--pg_user`: PostgreSQL username (default: root)
- `--pg_pass`: PostgreSQL password (default: root)
- `--pg_host`: PostgreSQL host (default: localhost)
- `--pg_port`: PostgreSQL port (default: 5432)
- `--pg_db`: Database name (default: ny_taxi)
- `--target-table`: Target table name (default: yellow_taxi_data)

## Data Source

NYC Taxi data from: https://github.com/DataTalksClub/nyc-tlc-data

## Technologies

- **Python**: Data processing and pipeline orchestration
- **PostgreSQL**: Data warehouse
- **Docker**: Containerization
- **SQLAlchemy**: ORM and database connections
- **Click**: Command-line interface
- **Pandas**: Data manipulation

## Future Enhancements

- [ ] Multi-month data loading
- [ ] Data quality validation
- [ ] Data enrichment and transformation
- [ ] Pipeline orchestration (Airflow/dbt)
- [ ] Monitoring and alerting
- [ ] Automated testing

## Contributing

1. Create a feature branch
2. Make your changes
3. Commit and push
4. Create a pull request

## License

MIT