# FinTel Project — Version and Execution Guide

**Purpose:** Rebuild and run this project on another Windows machine with the same configuration and behavior.

This document records the verified virtual environments, package versions, runtime dependencies, required services, and execution order used in the current workspace.

> Important: Do not copy the `*_venv` folders or `.venv` folder into a different machine. Recreate virtual environments and install packages after cloning the project. If a package is not available on the target Python version, use the same major/minor Python version first.

## 1. System requirements

| Component              | Verified version/configuration                                        |
| ---------------------- | --------------------------------------------------------------------- |
| Operating system       | Windows                                                               |
| Java                   | OpenLogic OpenJDK 17.0.20+8 (Java 17)                                 |
| Kafka                  | Apache Kafka 4.4.0, Scala 2.13, installation at `C:\kafka_2.13-4.4.0` |
| Kafka broker           | `localhost:9092`                                                      |
| Hadoop Windows utility | `C:\hadoop\bin\winutils.exe`                                          |
| PostgreSQL             | Enabled for Gold v4 through the project-root `.env`                   |
| Gold database          | `fintel_db`                                                           |
| Gold schema            | `fintel_gold`                                                         |

For Spark jobs, set the environment in each relevant terminal:

```powershell
$env:HADOOP_HOME = "C:\hadoop"
$env:PATH = "C:\hadoop\bin;$env:PATH"
$env:PYTHONFAULTHANDLER = "1"
$env:PYTHONUNBUFFERED = "1"
```

## 2. Virtual environment inventory

| Environment  | Python |    pip | Project purpose                                     | Base interpreter                        |
| ------------ | -----: | -----: | --------------------------------------------------- | --------------------------------------- |
| `.venv`      | 3.12.2 |   24.0 | Root news pipeline, Bronze/Silver/Gold dependencies | `C:\Program Files\Python312\python.exe` |
| `gold_venv`  | 3.12.2 |   24.0 | Gold v4 launcher and PostgreSQL/Spark jobs          | `C:\Program Files\Python312\python.exe` |
| `stock_venv` | 3.14.7 | 26.2.1 | Stock Kafka producer and stock packages             | `C:\Program Files\Python314\python.exe` |
| `s_venv`     | 3.14.7 | 26.2.1 | Streamlit/dashboard and database access             | `C:\Program Files\Python314\python.exe` |

### Virtual environment rebuild commands

Run these commands from the project root.

```powershell
# Root news environment
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip==24.0
python -m pip install -r .\requirements.txt

# Gold environment
py -3.12 -m venv gold_venv
.\gold_venv\Scripts\Activate.ps1
python -m pip install --upgrade pip==24.0
python -m pip install -r .\requirements.txt

# Stock environment
py -3.14 -m venv stock_venv
.\stock_venv\Scripts\Activate.ps1
python -m pip install --upgrade pip==26.2.1
python -m pip install kafka-python requests truststore pyspark==4.1.1 delta-spark==4.3.1

# Dashboard environment
py -3.14 -m venv s_venv
.\s_venv\Scripts\Activate.ps1
python -m pip install --upgrade pip==26.2.1
python -m pip install -r .\dashboard\req.txt
```

## 3. Requirement files

### Project root `requirements.txt`

- `feedparser`
- `requests`
- `kafka-python`
- `python-dotenv`
- `truststore`
- `sentence-transformers`
- `pyspark==4.3.0`
- `pandas>=2.2,<3.0`
- `pyarrow>=18,<25`
- `numpy>=1.26,<3.0`
- `beautifulsoup4>=4.12,<5.0`
- `transformers>=4.45,<5.0`
- `torch>=2.7,<3.0`
- `safetensors>=0.4,<1.0`

### `silver_news/requirements.txt`

- `pyspark==4.3.0`
- `pandas>=2.2,<3.0`
- `pyarrow>=18,<25`
- `numpy>=1.26,<3.0`
- `beautifulsoup4>=4.12,<5.0`
- `transformers>=4.45,<5.0`
- `torch>=2.7,<3.0`
- `safetensors>=0.4,<1.0`

### `dashboard/req.txt`

- `streamlit>=1.37`
- `pandas>=2.0`
- `plotly>=5.20`
- `deltalake>=0.18`
- `duckdb>=1.0`
- `psycopg[binary]>=3.2,<4`
- `python-dotenv`

### `Market_ticker/requirements.txt`

- `kafka-python`
- `requests`
- `truststore`
- `pyspark==4.1.1`
- `delta-spark==4.3.1`

## 4. Verified exact package versions

### `.venv` — Python 3.12.2, pip 24.0

```text
beautifulsoup4==4.15.0
certifi==2026.10.23
charset-normalizer==3.5.2
cloudpickle==3.1.3
colorama==0.4.6
feedparser==6.0.14
feedparser-sgmllib==2.1.0
filelock==4.2.12
fsspec==2026.9.0
huggingface_hub==0.36.2
idna==3.20
Jinja2==3.1.6
joblib==1.6.0
kafka-python==3.0.13
MarkupSafe==3.0.4
mpmath==1.3.0
narwhals==2.29.0
networkx==3.7
numpy==2.5.5
packaging==26.3
pandas==2.3.3
py4j==0.10.9.9
pyarrow==24.0.0
pyspark==4.3.0
python-dateutil==4.0.0
python-dotenv==1.2.4
pytz==2026.6
PyYAML==6.0.3
regex==2026.11.19
requests==2.34.2
safetensors==0.8.0
scikit-learn==1.9.1
scipy==1.18.1
sentence-transformers==5.7.0
setuptools==84.2.1
soupsieve==4.1.2
sympy==1.14.0
threadpoolctl==3.8.0
tokenizers==0.22.2
torch==2.15.0
tqdm==4.70.1
transformers==4.57.6
truststore==0.10.5
typing_extensions==4.16.0
urllib3==2.8.0
```

### `gold_venv` — Python 3.12.2, pip 24.0

```text
delta_spark==4.3.0
importlib_metadata==8.7.1
numpy==2.5.5
pandas==3.1.1
psycopg==3.3.9
psycopg-binary==3.3.9
psycopg2-binary==2.9.13
py4j==0.10.9.9
pyarrow==26.0.1
pyspark==4.1.1
python-dateutil==4.0.0
python-dotenv==1.2.4
typing_extensions==4.16.0
tzdata==2026.6
zipp==4.1.2
```

### `s_venv` — Python 3.14.7, pip 26.2.1

```text
altair==6.3.0
anyio==4.16.0
arro3-core==0.9.1
attrs==26.1.0
certifi==2026.11.20
charset-normalizer==3.5.2
click==8.5.1
deltalake==1.6.6
Deprecated==3.0.1
duckdb==2.0.1
h11==0.16.0
idna==3.20
itsdangerous==2.2.0
Jinja2==3.1.6
jsonschema==4.26.0
jsonschema-specifications==2025.9.1
MarkupSafe==3.0.4
narwhals==2.29.0
numpy==2.5.5
packaging==26.3
pandas==3.1.1
pillow==13.0.0
plotly==7.1.0
protobuf==7.36.2
psycopg==3.3.9
psycopg-binary==3.3.9
psycopg2-binary==2.9.13
pyarrow==26.0.1
pydeck==0.9.3
python-dateutil==4.0.0
python-dotenv==1.2.4
python-multipart==0.0.34
referencing==0.37.0
requests==2.34.2
rpds-py==2026.9.1
starlette==1.10.0
streamlit==1.67.0
typing_extensions==4.16.0
tzdata==2026.6
urllib3==2.8.0
uvicorn==0.54.0
watchdog==7.1.1
websockets==17.4
wrapt==2.5.2
```

### `stock_venv` — Python 3.14.7, pip 26.2.1

```text
certifi==2026.10.23
charset-normalizer==3.5.2
delta_spark==4.3.1
idna==3.20
importlib_metadata==8.7.1
kafka-python==3.0.13
py4j==0.10.9.9
pyspark==4.1.1
requests==2.34.2
truststore==0.10.5
urllib3==2.8.0
zipp==4.1.2
```

## 5. Kafka and topic configuration

| Setting                         | Value                                 |
| ------------------------------- | ------------------------------------- |
| Broker                          | `localhost:9092`                      |
| Stock topic                     | `stock-prices`                        |
| News topic                      | `raw-news-events`                     |
| Consumer offset commits         | Manual after successful Bronze writes |
| News producer interval          | 15 minutes                            |
| Stock producer publish interval | 100 milliseconds                      |

Start Kafka using the existing cluster configuration; do not format storage or create a new cluster ID unless rebuilding the installation completely.

```powershell
cd C:\kafka_2.13-4.4.0
.\bin\windows\kafka-server-start.bat .\config\server-new.properties
```

## 6. Required `.env` settings

Create a project-root `.env`. Keep passwords and API keys private.

```dotenv
FINTEL_PG_ENABLED=1
FINTEL_PG_DB=fintel_db
FINTEL_PG_SCHEMA=fintel_gold
FINTEL_PG_HOST=localhost
FINTEL_PG_PORT=5432
FINTEL_PG_USER=<your-postgresql-user>
FINTEL_PG_PASSWORD=<your-postgresql-password>
```

Set optional API keys or service settings only in the terminal or `.env` used by the component that requires them.

## 7. Execution order

Use separate PowerShell terminals.

### Terminal 1 — Kafka

```powershell
cd C:\kafka_2.13-4.4.0
.\bin\windows\kafka-server-start.bat .\config\server-new.properties
```

### Terminal 2 — News producer

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\.venv\Scripts\Activate.ps1
python .\news_bronze\producers\news\news_producer.py
```

Confirm the exact producer path in the cloned project if it differs. The news Bronze consumer and Silver pipeline should use the matching component paths below.

### Terminal 3 — News Bronze consumer

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\.venv\Scripts\Activate.ps1
python .\news_bronze\consumers\news_bronze_consumer.py
```

### Terminal 4 — Silver news pipeline

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\.venv\Scripts\Activate.ps1
python .\silver_news\src\run_silver_pipeline.py
```

Use `--once` for one batch instead of continuous mode:

```powershell
python .\silver_news\src\run_silver_pipeline.py --once
```

### Terminal 5 — Stock producer

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\stock_venv\Scripts\Activate.ps1
python .\Market_ticker\stock_producer.py
```

Optional IndianAPI key:

```powershell
$env:INDIANAPI_KEY = "YOUR_KEY_HERE"
```

### Terminal 6 — Stock Silver job

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\stock_venv\Scripts\Activate.ps1
$env:HADOOP_HOME = "C:\hadoop"
$env:PATH = "C:\hadoop\bin;$env:PATH"
python .\Market_ticker\silver\stock_silver.py
```

### Terminal 7 — Gold v4

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\gold_venv\Scripts\Activate.ps1
$env:HADOOP_HOME = "C:\hadoop"
$env:PATH = "C:\hadoop\bin;$env:PATH"
python .\main_v4.py
```

The Gold v4 batch file is also available:

```powershell
.\run_gold_v4.bat
```

Gold v4 uses isolated checkpoints at `data/checkpoints/gold_v4` and writes to PostgreSQL schema `fintel_gold`.

### Terminal 8 — Dashboard

```powershell
cd C:\Users\2000209445\Desktop\FINTEL_UPDATE
.\s_venv\Scripts\Activate.ps1
streamlit run .\dashboard\app.py
```

Alternative dashboard entry points, if selected:

```powershell
streamlit run .\dashboard\stream.py
streamlit run .\Appp.py
streamlit run .\new_app.py
streamlit run .\new-streamlit.py
```

## 8. Stop order

1. Stop the dashboard.
2. Stop Gold v4.
3. Stop the stock Silver job.
4. Stop the stock producer.
5. Stop the news Silver pipeline and Bronze consumer.
6. Stop the news producer.
7. Stop Kafka last.

Do not delete checkpoint folders or Delta/Gold data directories while streaming jobs are running.

## 9. Main data and checkpoint locations

| Component           | Location                                        |
| ------------------- | ----------------------------------------------- |
| Stock Silver data   | `Market_ticker/silver/data/stock_silver`        |
| Stock quarantine    | `Market_ticker/silver/data/stock_quarantine`    |
| Stock checkpoint    | `Market_ticker/silver/checkpoints/stock_silver` |
| Silver news batches | `silver_news/data/silver/news_by_ticker`        |
| Gold v4 checkpoint  | `data/checkpoints/gold_v4`                      |
| Gold v4 news inbox  | `data/gold_v4/news_stream_input`                |
| Gold audit output   | `data/audit/`                                   |
| Pipeline logs       | `logs/`                                         |

## 10. Reproducibility checklist

- [ ] Windows machine prepared.
- [ ] Java 17 installed and available on `PATH`.
- [ ] Hadoop and `winutils.exe` configured at `C:\hadoop`.
- [ ] Kafka 4.4.0/Scala 2.13 installation available.
- [ ] Kafka broker started on `localhost:9092`.
- [ ] Python 3.12.2 installed for `.venv` and `gold_venv`.
- [ ] Python 3.14.7 installed for `stock_venv` and `s_venv`.
- [ ] All virtual environments recreated.
- [ ] Project-root `.env` configured with PostgreSQL credentials.
- [ ] PostgreSQL database and `fintel_gold` schema available.
- [ ] News and stock Kafka topics exist or are auto-created.
- [ ] Existing checkpoints backed up before a new test run if changing code or checkpoint lineage.
- [ ] Package versions checked with `python -m pip freeze` before release.
